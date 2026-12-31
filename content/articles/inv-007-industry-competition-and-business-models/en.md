---
lang: en
title: Industry Competition and Business Models
slug: industry-competition-and-business-models
summary: "Judge whether profits can persist through industry structure, unit economics and capital returns: start with the profit pool and entry barriers, then compute customer lifetime value and acquisition-cost payback; all example numbers are hypothetical."
---


## Problem and output

This analysis asks whether an industry allows excess returns to persist and whether a business model turns revenue into cash and capital returns. Inputs are Form 10-K business and risk disclosures, financial data, industry shares and unit economics. Outputs are an industry map, a business-model table, unit economics, a competitive-advantage judgment, stress tests and falsification conditions. It does not by itself produce a valuation or a recommendation.

## Inputs and data requirements

- Form 10-K Item 1 “Business” requires a description of the company’s business including its main products and services, the subsidiaries it owns and the markets it operates in; competition, regulation, labor issues, special operating costs and seasonal factors are things the section “may also include”, not separately mandated items. Item 1A “Risk Factors” covers the most significant risks, and the guide says companies “generally list the risk factors in order of their importance” [1].
- Annual report and notes: revenue mix, gross margin, capex, working capital and segments.
- Industry data: competitors, shares, barriers, prices and capacity, with the market definition and data year stated.
- Unit economics: customers, ARPU, gross margin, churn, CAC and payback; three to five peers, five years.

## Assumptions

A subscription software company has 1,000 customers, $10,000 annual ARPU, 80% gross margin, 10% annual churn and $30,000 CAC. Each customer generates $8,000 annual gross profit; CAC payback 3.75 years, LTV $80,000, LTV/CAC 2.67.

## Steps

1. Define the market and unit; avoid a narrow definition that inflates share.
2. Map structure: competitors, shares, capacity, price wars, bargaining power, substitutes and barriers; the textbook defines monopolistic competition as “many firms competing against each other, but selling products that are distinctive in some way”, and a monopolistic competitor earning profits “must expect the entry of firms with similar, but differentiated, products” [3]; the statement that “oligopoly has higher entry barriers” is this article's own four-way market-structure classification - section 10.1 contains no discussion of oligopoly (the word occurs 0 times) - so it carries no citation.
3. Describe the model: who pays, for what, pricing, recurrence, costs and capital intensity.
4. Calculate unit economics: `LTV = ARPU × gross margin / churn` (undiscounted, with `1 / churn` as the average customer life); `CAC payback = CAC / (ARPU × gross margin)`, in years, without churn or discounting; `LTV/CAC = LTV / CAC`; `ROIC = NOPAT / invested capital`.
5. Test the advantage: compare gross margin, ROIC and cash conversion with peers across the cycle; trace it to cost, differentiation, switching costs, network effects, intangible assets or scale.
6. Stress: price -10%, churn 15%, CAC +20%, input costs +10%; see what breaks. The example provides no cost base, so the +10% cost shock is only a checklist item, not a numeric demonstration; actual payback also lengthens with churn.
7. Falsify: two consecutive years of falling share, a 5 percentage-point gross-margin decline or payback above 4 years means redoing the judgment.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-007-chain-title fig-inv-007-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-007-chain-title">Industry Competition and Business Models: three-stage chain</title>
    <desc id="fig-inv-007-chain-desc">Map the industry: Profit pool, share, barriers; Test the advantage: ROIC, margins, cash conversion; Stress test: Price cuts, churn, higher costs</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Map the industry</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Profit pool, share, barriers</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Test the advantage</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">ROIC, margins, cash conversion</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Stress test</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Price cuts, churn, higher costs</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in Industry Competition and Business Models — Map the industry → Test the advantage → Stress test. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Example

A 10% price cut takes ARPU to $9,000 and annual gross profit to $7,200; when churn rises 5 percentage points to 15%, LTV falls to $48,000, LTV/CAC to 1.60 and payback rises to 4.17 years. Revenue down 10% and churn up 5 percentage points are enough to worsen the unit economics. Taking CAC alone, a 20% increase moves it from $30,000 to $36,000: payback becomes `36,000 / 8,000 = 4.50` years and LTV/CAC `80,000 / 36,000 = 2.22`, already past the 4-year falsification line; combine the price cut with the higher CAC and LTV/CAC falls further to `48,000 / 36,000 = 1.33` with payback of `36,000 / 7,200 = 5.00` years. Coca-Cola's 2025 Form 10-K shows a different model: its concentrate operations sell beverage concentrates to authorized bottlers, and the filing names PepsiCo a primary competitor [2]. Competition ultimately shows up in price, churn and acquisition cost, not in share alone - this article's judgment. “Our concentrate operations typically generate net operating revenues by selling beverage concentrates, sometimes referred to as “beverage bases,” syrups, including fountain syrups, and certain finished beverages to authorized bottling operations (to which we typically refer as our “bottlers” or our “bottling partners”)”; the filing's competitor sentence reads: “In many of the countries in which we do business, PepsiCo, Inc. is a primary competitor. Other significant competitors include, but are not limited to, Nestlé S.A., Keurig Dr Pepper Inc., Danone S.A., Suntory Beverage & Food Limited, Anheuser-Busch InBev, Kirin Holdings, Heineken N.V., Diageo plc and Red Bull GmbH” [2].

## Interpreting the result

Industry structure sets the size and stability of the profit pool; the business model determines how much of it a company captures and how much capital it needs. High share does not guarantee high returns: with price competition, capital intensity or strong bargaining power on either side of the industry, share can be low-return scale. A niche leader with high switching costs and low capital needs can earn a higher ROIC. Because `ROIC = after-tax operating margin × capital turnover`, asset-light and asset-heavy models cannot be compared on gross margin alone. The final evidence is ROIC above the cost of capital across the cycle, with cash flow keeping up with profit.

## Failure conditions

- the market is defined too narrowly or too broadly, so shares and rivalry are not comparable
- management adjectives are used in place of share, price and ROIC data
- gross margins are compared across accounting policies without adjusting for capitalization or leases
- capex and working capital are ignored, so growth is treated as value
- a single year is read as a cyclical peak, and private or import competitors are ignored
- churn is left undefined in the LTV/CAC ratio, time units are mixed, or no falsification condition is set

## Verification

1. Recompute revenue as customers × ARPU and payback from gross profit and CAC.
2. Compare five-year ROIC and cash conversion across three to five peers after putting them on the same accounting basis.
3. Change price, churn and CAC one at a time; check whether the conclusion flips.
4. Check share with two sources and test whether the cycle or regulation changes barriers.

## Reproduction

The industry table lists market definition, competitors, shares, barriers, prices, bargaining power and substitutes; the model table lists revenue, pricing, costs, capital intensity and distribution; unit economics lists customers, ARPU, gross margin, churn, CAC, LTV and payback, with peer comparisons and stress tests.

<!-- kp-supplement:start -->
## Knowledge-point review

### industry structure

**Definition**: Industry structure covers firm numbers, concentration, entry barriers, bargaining with suppliers and buyers, and substitution.

**Mechanism**: Five forces, life cycle and regulation shape the profit pool; concentration does not guarantee profit, and competition and capacity discipline matter.

**Example**: For example, airlines have high entry barriers but are capital-intensive and price-competitive, so profits are volatile.

**Boundary**: Structure is not static; technology, regulation and globalisation shift boundaries, and concentration alone does not equal profitability.

### business model

**Definition**: A business model explains how a firm creates value, whom it charges, its cost structure and cash cycle.

**Mechanism**: Revenue model, acquisition, retention, pricing power and capital intensity determine scalability and cash conversion; subscriptions, platforms and projects differ.

**Example**: For example, software subscriptions invest in acquisition then charge recurring fees, so retention and cash flow drive value; construction recognises revenue by progress.

**Boundary**: A business model is not a story; unit economics, customer lifetime value, working capital and imitation determine durability, and growth can burn cash.

### competitive advantage

**Definition**: Competitive advantage is a firm's durable ability to beat rivals through lower cost, higher value or stronger lock-in.

**Mechanism**: Cost advantage comes from scale, technology and supply chains; differentiation from brand, networks and switching costs; it must be defensible and cash-generative.

**Example**: For example, a cosmetics brand can charge a premium, but heavy advertising may prevent the advantage from becoming profit.

**Boundary**: Advantage is not permanent; substitution, regulation, habits and imitation erode it, and a moat can be a cycle or accounting illusion.

### corporate governance

**Definition**: Corporate governance allocates rights, oversight and incentives among shareholders, boards, managers and stakeholders.

**Mechanism**: Boards, audit, disclosure, pay and voting protect capital; controlling holders, dual-class shares and related-party deals are key risks.

**Example**: For example, an independent audit committee constrains related-party transactions and protects minority shareholders.

**Boundary**: Governance is not just attendance and bylaws; family control, political ties and informal incentives shape decisions, and formal independence can be captured.

### capital allocation and KPIs

**Definition**: Capital allocation is management's choice among capex, M&A, R&D, dividends, buybacks and debt repayment; KPIs measure operating efficiency.

**Mechanism**: ROIC, incremental returns, cash flow, unit cost and retention determine allocation quality, and KPIs should match strategy and cost of capital.

**Example**: For example, a firm using free cash flow to buy back undervalued shares may raise per-share value if returns exceed project investment.

**Boundary**: More KPIs are not better; accounting metrics can be managed, growth alone ignores capital cost, and allocation is distorted by incentives and empire building.
### Data and institutional check: industry structure

Before using "industry structure" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns business model.

Third, the institutional boundary. barriers to entry is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: industry structure

Learning "industry structure" should not stop at a definition. The real exercise is to separate it from "business model": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "barriers to entry" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of industry structure still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind business model reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "industry structure" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "business model" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: industry structure, business model, competitive advantage

| Check | Question | Failure signal |
| --- | --- | --- |
| industry structure | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| business model | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| competitive advantage | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (INV-M04)

This module registers 5 knowledge points: industry structure; business model; competitive advantage; corporate governance; capital allocation and KPIs. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- industry structure (linked articles: INV-007, INV-029, INV-039): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- business model (linked articles: INV-007, INV-029, INV-039): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- competitive advantage (linked articles: INV-007, INV-029, INV-039): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- corporate governance (linked articles: INV-007, INV-029, INV-039): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- capital allocation and KPIs (linked articles: INV-007, INV-029, INV-039): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

### Knowledge check record (INV-M04)

For each point below, record the definition source, its link to neighbouring points and one reproducible example, then compare wording across the linked articles (INV-007, INV-029, INV-039, INV-007, INV-029, INV-039). If the wording differs, state whether the gap comes from period, sample or indicator definition before revising the text or narrowing the claim, and keep the record for the next update. Steps: (1) around "industry structure", record the definition source, link to adjacent points and a reproducible example; (2) around "business model", record the definition source, link to adjacent points and a reproducible example; (3) around "competitive advantage", record the definition source, link to adjacent points and a reproducible example; (4) around "corporate governance", record the definition source, link to adjacent points and a reproducible example; (5) around "capital allocation and KPIs", record the definition source, link to adjacent points and a reproducible example; cross-check the wording in the linked articles; if definitions differ, state the period, sample or indicator definition causing the gap, then revise or narrow the claim.

## Related

- Continue with: Industry Map: A Diligence Checklist from Value Chain to Capital Returns (INV-039), Industry Competition and Business Models: Case Study on "Industry Structure" and "Business Models" (INV-057), Industry Structure and Moats: Five Forces, Entry Barriers and Sustainable Returns on Capital (INV-065).
- Required prerequisite: Building an Investment Research Process (INV-005).
- Related reading: The Accounting Equation (FIN-017), Choosing an Investment Benchmark (INV-004), Data Units and Statistical Definitions (RES-001).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Industry Competition and Business Models: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Industry Competition and Business Models — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Industry Competition and Business Models: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Judge if profits</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">can persist…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Judge if profits</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> can persist</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">through industry</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> structure,</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">unit economics…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The industry…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The industry</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">table lists</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">market definitio</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">n, competitors…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Form 10-K Item 1</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">“Business”…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Form 10-K Item</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1 “Business”</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">requires a</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">description of</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the company’s…</text>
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
  <figcaption>Figure 2: Industry Competition and Business Models — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Industry Competition and Business Models: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Industry Competition and Business Models: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the market is defined too</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">narrowly or too broadly, so</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">shares and rivalry are not</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">comparable management…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">This analysis asks whether</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">an industry allows excess</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">returns to persist and</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">whether a business model…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Industry Competition and Business Models — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Industry Competition and Business Models: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Industry Competition and Business Models: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Judge if profits can</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">persist through…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the market is</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">defined too narrowly…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">This analysis asks if an</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">industry allows excess returns…</text>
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
  <figcaption>Figure 4: Industry Competition and Business Models — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Concept.** Why does high market share not guarantee high ROIC?
2. **Calculation.** Using the example numbers, what are LTV/CAC and the payback period in the base case? What do they become after a 10% price cut and churn of 15%?
3. **Applicability.** Which measures matter for a low-margin retailer versus software?
4. In 100 words, state the core metric in "Industry Competition and Business Models", including its denominator and unit.
5. Write "industry structure" and "business model" as observable variables and name the time gap between them.
6. Find one rule change in "barriers to entry" and explain how it changes sample coverage.
7. In "Industry Competition and Business Models": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Industry Competition and Business Models": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Industry Competition and Business Models": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Counterfactual arithmetic.** Choose one key parameter in "Industry Competition and Business Models", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
11. **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
12. **Source check (advanced).** In "Industry Competition and Business Models", which claim does registered core source [1] ("How to Read a 10-K") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Building an Investment Research Process (INV-005). Using the core concepts of "Industry Competition and Business Models", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Profit pool, capital intensity, price competition and bargaining power may prevent scale from becoming returns; share is not a moat.

**2.** Base: LTV $80,000, LTV/CAC 2.67, payback 3.75 years. After: LTV $48,000, LTV/CAC 1.60, payback 4.17 years.

**3.** Retail needs inventory turnover, gross margin and working capital; software needs churn, CAC payback, LTV/CAC and retention.

**12.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "How to Read a 10-K" (https://www.sec.gov/answers/reada10k.htm, accessed 2026-11-03), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Building an Investment Research Process (INV-005). In light of the article's core idea: Example: For example, airlines have high entry barriers but are capital-intensive and price-competitive, so profits are volatile. Also state the boundary or counterexample: Example: For example, airlines have high entry barriers but are capital-intensive and price-competitive, so profits are volatile. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-007-01"></div>

<div data-photo="PH-INV-007-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | Item 1 of Form 10-K describes the main products and services, markets, competition, regulation and cost structure; Item 1A lists risk factors in order of importance. The 10-K guide, read this pass (HTTP 200, 13,114 characters extracted), says: “Item 1 - “Business” requires a description of the company’s business, including its main products and services, what subsidiaries it owns, and what markets it operates in. This section may also include information about recent events, competition the company faces, regulations that apply to it, labor issues, special operating costs, or seasonal factors.” and “Item 1A - “Risk Factors” includes information about the most significant risks that apply to the company or to its securities. Companies generally list the risk factors in order of their importance.”. Two qualifications the body must keep: the extra items for Item 1 are “may also include”, not required, and the ordering in Item 1A is stated as a practice (“generally”), not a hard rule. |
| [2] The Coca-Cola Company (filed with the U.S. Securities and Exchange Commission) | Coca-Cola's 2025 Form 10-K states in Item 1 that its concentrate operations generate revenue by selling beverage concentrates to authorized bottling operations, and names PepsiCo, Inc. as a primary competitor. The Coca-Cola 2025 Form 10-K, read this pass (HTTP 200, 661,253 characters extracted), states: “Our concentrate operations typically generate net operating revenues by selling beverage concentrates, sometimes referred to as “beverage bases,” syrups, including fountain syrups, and certain finished beverages to authorized bottling operations (to which we typically refer as our “bottlers” or our “bottling partners”)” and “In many of the countries in which we do business, PepsiCo, Inc. is a primary competitor. Other significant competitors include, but are not limited to, Nestlé S.A., Keurig Dr Pepper Inc., Danone S.A., Suntory Beverage & Food Limited, Anheuser-Busch InBev, Kirin Holdings, Heineken N.V., Diageo plc and Red Bull GmbH.”. Two narrowing consequences: PepsiCo is described as a primary competitor “in many of the countries in which we do business” - the same sentence then names Nestlé, Keurig Dr Pepper, Danone, Suntory, Anheuser-Busch InBev, Kirin, Heineken, Diageo and Red Bull - and the textbook claim that oligopolies have high entry barriers has no counterpart in source 3's section 10.1 (the word oligopoly occurs 0 times there), so the body now presents it as this article's own classification instead of attributing it. |
| [3] OpenStax | Monopolistic competition involves many firms selling differentiated products with easy entry, while oligopoly involves high barriers to entry; the distinction helps classify industry structure. Source 3 (OpenStax section 10.1) was fetched this pass (HTTP 200, 29,926 characters extracted). It supports verbatim that monopolistic competition “involves many firms competing against each other, but selling products that are distinctive in some way” and that a monopolistic competitor who earns profits “must expect the entry of firms with similar, but differentiated, products”. It says nothing about oligopoly or entry barriers (the word occurs 0 times), so the earlier support statement for that clause is withdrawn and the body now labels the clause as this article's own classification. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] FINRA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Energy use (kg of oil equivalent) per $1,000 GDP (constant 2021 PPP)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “B-READY: Business Insolvency: Overall Score” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “B-READY: Business Insolvency Pillar 1: Quality of Regulations for Judicial Insolvency Proceedings” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “B-READY: Business Location: Overall Score” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “B-READY: Business Location Pillar 1: Quality of Regulations for Business Location” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Securities and Exchange Commission. “How to Read a 10-K.” <https://www.sec.gov/answers/reada10k.htm> (accessed 2026-10-30)
2. The Coca-Cola Company. “Annual Report on Form 10-K for the fiscal year ended December 31, 2025.” <https://www.sec.gov/Archives/edgar/data/21344/000162828026010047/ko-20251231.htm> (accessed 2026-10-30)
3. OpenStax. “Principles of Economics 3e, 10.1 Monopolistic Competition.” <https://openstax.org/books/principles-economics-3e/pages/10-1-monopolistic-competition> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
7. World Bank. *Energy use (kg of oil equivalent) per $1,000 GDP (constant 2021 PPP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EG.USE.COMM.GD.PP.KD> (accessed 2026-12-19)
8. World Bank. *B-READY: Business Insolvency: Overall Score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BI.OS> (accessed 2026-12-19)
9. World Bank. *B-READY: Business Insolvency Pillar 1: Quality of Regulations for Judicial Insolvency Proceedings — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BI.P1> (accessed 2026-12-19)
10. World Bank. *B-READY: Business Location: Overall Score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BL.OS> (accessed 2026-12-19)
11. World Bank. *B-READY: Business Location Pillar 1: Quality of Regulations for Business Location — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BL.P1> (accessed 2026-12-19)
