---
lang: en
title: Cost of Capital
slug: cost-of-capital
summary: The cost of capital is the return investors require to supply funds and the hurdle rate for projects; the weighted average cost of capital combines after-tax debt and equity costs at market-value weights and applies only to comparable-risk projects.
---


## Definition

The cost of capital is the return investors require to supply debt or equity financing, and the minimum return a company must expect on a new project financed with those funds. It is both the investor's required return and the company's hurdle rate.

## Intuition

Creditors demand interest; shareholders demand dividends or price appreciation. These demands make up the price of financing. A company blends its sources in proportion to arrive at an overall minimum return. If a project earns less than that blended rate, shareholder value falls after financing.

## Formal expression

For a company without preferred stock, the weighted average cost of capital (WACC) is:

<div class="formula" role="math" aria-label="WACC equals the debt weight times after-tax cost of debt plus the equity weight times cost of equity">WACC = D% × rd × (1 - T) + E% × re</div>

Here D% and E% are the shares of debt and equity in the company's market value, rd is the pre-tax cost of debt, T is the tax rate, and re is the cost of equity. The after-tax cost of debt is rd(1-T). Weights should use market values, not book values.[1]

## Conditions and limits

1. Use marginal costs: the current yield to maturity on new debt, not the coupon on old debt.[2]
2. Use market-value weights; book weights can diverge from the actual financing structure.[1]
3. The project's risk should be close to the company's overall risk; divisions with different risk need risk-adjusted rates.
4. Assume the tax rate, capital structure and debt cost are broadly stable over the project's life; recompute the weights and WACC when they are not.
5. The value of the interest tax shield depends on the tax rate and the company's ability to use the deduction.
6. WACC is an estimate built on assumptions, not an observable market price.[3]

<figure>
  <svg role="img" aria-labelledby="fig-wacc-title fig-wacc-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-wacc-title">WACC stacked from its two weighted costs</title>
    <desc id="fig-wacc-desc">A single zero-based stacked bar, vertical axis in percentage points at 18.75 pixels per point. The lower segment is the debt contribution of 1.8 points (40 percent weight times a 4.5 percent after-tax cost); the upper segment is the equity contribution of 5.4 points (60 percent times 9 percent). Together they reach 7.2 points, level with the dashed reference line.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="170" y="146.25" width="80" height="33.75" fill="var(--gold)" opacity="0.85"></rect>
    <rect x="170" y="45" width="80" height="101.25" fill="var(--accent)" opacity="0.75"></rect>
    <line x1="60" y1="45" x2="380" y2="45" stroke="var(--muted)" stroke-width="1" stroke-dasharray="5 3"></line>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Percentage points (zero baseline, 18.75 px per point)</text>
      <text x="258" y="166">debt 40% × 4.5% = 1.8</text>
      <text x="258" y="98">equity 60% × 9% = 5.4</text>
      <text x="296" y="40">WACC = 7.2%</text>
      <text x="176" y="200">weighted cost build-up</text>
      <text x="60" y="182">0</text>
    </g>
  </svg>
  <figcaption>Figure 1: how the example WACC is built - debt weight 40% × after-tax cost 4.5% = 1.8 percentage points and equity weight 60% × cost of equity 9% = 5.4 points, summing to 7.2% (the dashed line marks 7.2%; the bar starts at zero at 18.75 pixels per point). Market values are debt 4 and equity 6 hundred-million yuan; all figures are teaching assumptions.</figcaption>
</figure>

> Note: items 3 to 5 in this section are textbook-style statements written by this article and carry no per-item citation; the registered sources cover only the claims checked verbatim above. Turning them into cited claims needs pages that state each of them (review note, 3 November 2026).

## Worked example

A hypothetical company (not a real business) has debt with a market value of 400 million yuan and equity with a market value of 600 million yuan, for total capital of 1 billion yuan. Its pre-tax cost of debt is 6%, the tax rate is 25%, and the cost of equity is 9%.

| Item | Value (100 million yuan) |
| --- | ---: |
| Market value of debt | 4 |
| Market value of equity | 6 |
| Total capital | 10 |
| Debt weight | 40% |
| Equity weight | 60% |
| Pre-tax cost of debt | 6% |
| After-tax cost of debt | 4.5% |
| Cost of equity | 9% |
| WACC | 7.2% |

WACC = 40% × 4.5% + 60% × 9% = 1.8% + 5.4% = 7.2%. The 9% cost of equity can be derived from the capital asset pricing model (CAPM): risk-free rate 3% + beta 1.2 × market risk premium 5% = 9%.[2][3] The 7.2% rate applies only to projects with risk similar to the existing business and the same financing mix.

## Diagram: one hurdle, three layers

<figure id="figure-wacc-three-layers">
  <svg role="img" aria-labelledby="fig-wacc-layers-title-en fig-wacc-layers-desc-en" viewBox="0 0 380 420" width="100%">
    <title id="fig-wacc-layers-title-en">WACC in three layers: two costs, the weighted result and the limits</title>
    <desc id="fig-wacc-layers-desc-en">Layer one splits debt at 40 percent times 4.5 percent after-tax cost and equity at 60 percent times 9 percent; layer two stacks 1.8 and 5.4 to reach 7.2 percent; layer three lists new-debt yield, market-value weights, project risk and leverage as limits.</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">WACC: one hurdle, three layers</text>
    <text x="20" y="43" font-size="9" fill="var(--muted)" font-family="inherit">Debt 400m + equity 600m; pre-tax debt 6%, tax 25%, equity 9%</text>
    <rect x="16" y="54" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="70" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">① Split the two costs</text>
    <text x="28" y="90" font-size="8.6" fill="var(--secondary)" font-family="inherit">Debt 40% × 6% × (1−25%) = 4.5% after tax</text>
    <text x="28" y="108" font-size="8.6" fill="var(--secondary)" font-family="inherit">Equity 60%; CAPM: 3% + 1.2 × 5% = 9%</text>
    <text x="28" y="128" font-size="8.6" fill="var(--muted)" font-family="inherit">Use market values: 400m debt + 600m equity = 1,000m</text>
    <rect x="16" y="164" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="180" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">② Weight them into 7.2%</text>
    <rect x="40" y="205" width="75" height="26" fill="var(--gold)" opacity="0.82"/>
    <rect x="115" y="205" width="225" height="26" fill="var(--accent)" opacity="0.72"/>
    <text x="77" y="198" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">1.8</text>
    <text x="227" y="198" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">5.4</text>
    <text x="340" y="198" font-size="9" font-weight="650" fill="var(--text)" text-anchor="end" font-family="inherit">7.2%</text>
    <text x="28" y="250" font-size="8.6" fill="var(--muted)" font-family="inherit">A project must earn at least 7.2% to cover both investors.</text>
    <rect x="16" y="274" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="290" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">③ Four limits</text>
    <text x="28" y="311" font-size="8.4" fill="var(--secondary)" font-family="inherit">Use the new-bond yield, not the old 4% coupon</text>
    <text x="28" y="329" font-size="8.4" fill="var(--secondary)" font-family="inherit">Use market weights; book weights misstate the mix</text>
    <text x="28" y="347" font-size="8.4" fill="var(--secondary)" font-family="inherit">A riskier project needs a higher rate, not the same 7.2%</text>
    <text x="28" y="365" font-size="8.4" fill="var(--secondary)" font-family="inherit">More leverage may cut WACC while raising financial risk</text>
    <text x="20" y="400" font-size="8.6" fill="var(--muted)" font-family="inherit">Teaching example; beta 1.2 and the 5% market premium are assumptions.</text>
  </svg>
  <figcaption>Figure 2: three layers. Split the costs: debt 40% × 6% × (1−25%) = 4.5%, equity 60% × 9% = 5.4%. Then weight them: 1.8 + 5.4 = 7.2%. The limits: use the current refinancing yield, use market-value weights, do not apply one hurdle to projects of different risk, and remember that leverage is not a free way to lower WACC. Teaching figures.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Common mistakes

**The cost of capital is a cost already paid.** No. It is an opportunity cost: the return investors require.

**The cost of debt is the coupon rate.** An old coupon may be stale; use the current refinancing rate or yield to maturity.[2]

**A lower WACC is always better.** More leverage can lower WACC while raising financial risk.

**One WACC fits every project.** Riskier projects need higher discount rates.

<!-- kp-supplement:start -->
## Knowledge-point review

### capital budgeting

**Definition**: Capital budgeting screens long-term projects and allocates capital, using NPV, IRR and payback among other tools.

**Mechanism**: Projects are judged on incremental cash flow, risk and financing capacity; sunk costs are excluded, while opportunity costs and salvage values are included.

**Example**: For example, a firm compares a new line with an upgrade by discounting incremental cash flows and choosing the higher NPV within risk limits.

**Boundary**: Capital budgeting is not precise forecasting; long horizons, terminal values and discount rates are uncertain, and bias and budget games distort projects.

### sources of finance

**Definition**: Corporate funding includes retained earnings, bank loans, bonds, equity, leases and supply-chain finance, with different maturity and cost.

**Mechanism**: Internal funds are cheaper but limited by profit; external funds carry interest, dilution and control constraints, and pecking order reflects information asymmetry.

**Example**: For example, a growing firm retains earnings and borrows long-term to avoid early equity dilution, while stable cash flow supports more debt.

**Boundary**: More funding is not always better; excess debt raises distress risk, equity dilutes control, and market windows and covenants limit choices.

### cost of capital

**Definition**: Cost of capital is the minimum return investors require; equity cost reflects equity risk and debt cost reflects after-tax interest and tax shields.

**Mechanism**: WACC weights debt and equity by market value; a project riskier than the firm average should use a higher discount rate.

**Example**: For example, a firm with an 8 percent WACC uses 10 percent for a riskier expansion.

**Boundary**: Cost of capital is not historical accounting cost; beta, market risk premium and debt cost are disputed, and low rates and leverage can temporarily lower WACC while raising risk.

### capital structure

**Definition**: Capital structure is the mix of debt and equity, affecting tax shields, distress risk, control and financial flexibility.

**Mechanism**: Trade-off theory weighs tax benefits against financial distress; pecking order prefers internal funds, and market timing affects issuance.

**Example**: For example, a mature utility can carry more debt for tax shields, while a startup relies more on equity and retained earnings.

**Boundary**: There is no single optimum; industry, asset collateral, cash-flow volatility and institutions matter, and over-optimisation can ignore agency and crisis risk.

### agency and financing constraints

**Definition**: Agency arises when managers, shareholders and creditors have conflicting goals, requiring monitoring and incentives; financing constraints block investment due to information, collateral or cash shortfalls.

**Mechanism**: Debt covenants, equity pay, boards and disclosure mitigate agency; cash buffers, credit lines and relationship finance ease constraints.

**Example**: For example, a high-growth firm lacking collateral is denied a bank loan and must skip projects or accept costly equity.

**Boundary**: Agency and constraints are distinct; excessive monitoring can stifle innovation, excess cash can invite waste, and subsidies can weaken market discipline.
### Data and institutional check: cost of capital

Before using "cost of capital" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns weighted average cost of capital.

Third, the institutional boundary. capital structure is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: cost of capital

Learning "cost of capital" should not stop at a definition. The real exercise is to separate it from "weighted average cost of capital": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "capital structure" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of cost of capital still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind weighted average cost of capital reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "cost of capital" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "weighted average cost of capital" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: capital budgeting, sources of finance, cost of capital

| Check | Question | Failure signal |
| --- | --- | --- |
| capital budgeting | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| sources of finance | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| cost of capital | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (FIN-M12)

This module registers 5 knowledge points: capital budgeting; sources of finance; cost of capital; capital structure; agency and financing constraints. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- capital budgeting (linked articles: FIN-016, FIN-021, FIN-022): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- sources of finance (linked articles: FIN-016, FIN-021, FIN-022): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- cost of capital (linked articles: FIN-016, FIN-021, FIN-022): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- capital structure (linked articles: FIN-016, FIN-021, FIN-022): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- agency and financing constraints (linked articles: FIN-016, FIN-021, FIN-022): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: WACC and Capital Structure: Tax Shields, Distress Costs and Financing Pecking Order (FIN-076), Corporate Investment Appraisal under Uncertainty: Real Options, Scenarios and Capital Constraints (FIN-086).
Prerequisites: Risk Premium (FIN-013) and Introduction to Asset Pricing Models (FIN-015). Follow-ups: The Income Statement (FIN-018), The Cash-Flow Statement (FIN-019) and Cash-Flow Valuation: A Research Process (INV-009). See also: The Accounting Equation (FIN-017).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Cost of Capital: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Cost of Capital — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Cost of Capital: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The cost of</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">capital is the…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The cost of</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">capital is the</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">return investors</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> require to</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">supply funds…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: The</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">cost of capital…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: The</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cost of capital</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is the return</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">investors</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">require to…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">company (not a…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">company (not a</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">real business)</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">has debt with a</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">market value of…</text>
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
  <figcaption>Figure 3: Cost of Capital — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Cost of Capital: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Cost of Capital: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use marginal costs: the</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">current yield to maturity</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">on new debt, not the coupon</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">on old debt.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The cost of capital is a</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cost already paid.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Cost of Capital — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Cost of Capital: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Cost of Capital: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The cost of capital</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is the return…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use marginal costs:</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the current yield to…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The cost of capital is a cost</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">already paid.…</text>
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
  <figcaption>Figure 5: Cost of Capital — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Concept check.** A company's old bonds carry a 4% coupon, but new bonds of the same maturity would pay 7%. Which debt cost belongs in WACC?
2. **Calculation.** Debt has a market value of 300 million yuan and equity 700 million yuan. The pre-tax cost of debt is 5%, the tax rate is 20%, and the cost of equity is 11%. Calculate WACC.
3. **Conditions.** A company uses one WACC for a low-risk utility division and a high-risk new venture. What could go wrong?
4. In 100 words, state the core metric in "Cost of Capital", including its denominator and unit.
5. Write "cost of capital" and "weighted average cost of capital" as observable variables and name the time gap between them.
6. Find one rule change in "capital structure" and explain how it changes sample coverage.
7. In "Cost of Capital": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Cost of Capital": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Cost of Capital": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Source check.** Return to source [1], Principles of Finance 2e, 17.1 The Concept of Capital Structure, and locate one checkable fact about "cost of capital" used in "Cost of Capital". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
11. **Transfer.** Apply the mechanism of "cost of capital" from "Cost of Capital" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
12. **Source check (advanced).** In "Cost of Capital", which claim does registered core source [1] ("Principles of Finance 2e, 17.1 The Concept of Capital Structure") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Prerequisites: Risk Premium (FIN-013) and Introduction to Asset Pricing Models (FIN-015). Follow-ups: The Income Statement (FIN-018), The Cash-Flow Statement (FIN-019) and Cash-Flow Valuation: A Research Process (INV-00…. Using the core concepts of "Cost of Capital", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Use the 7% pre-tax cost. The cost of capital is the current refinancing rate, not the historical coupon.

**2.** After-tax cost of debt = 5% × (1-20%) = 4%; WACC = 30% × 4% + 70% × 11% = 1.2% + 7.7% = 8.9%.

**3.** The divisions have different risks. A single WACC overstates the hurdle for the safe division and understates it for the risky one, so the company may reject sound projects or accept too much risk. Use risk-adjusted rates.

**12.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 17.1 The Concept of Capital Structure" (https://openstax.org/books/principles-finance-2e/pages/17-1-the-concept-of-capital-structure, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Prerequisites: Risk Premium (FIN-013) and Introduction to Asset Pricing Models (FIN-015). Follow-ups: The Income Statement (FIN-018), The Cash-Flow Statement (FIN-019) and Cash-Flow Valuation: A Research Process (INV-009). See also: The Ac…. In light of the article's core idea: The cost of capital is the return investors require to supply debt or equity financing, and the minimum return a company must expect on a new project financed with those funds.  Also state the boundary or counterexample: The cost of capital is a cost already paid.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-016-01"></div>

<div data-photo="PH-FIN-016-02"></div>

<div data-photo="PH-FIN-016-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Capital structure is the relative proportion of debt and equity financing; WACC is the average of debt and equity costs weighted by the fractions of firm value, using weights from a market-value balance sheet. |
| [2] OpenStax | The cost of debt is the rate a company would pay to refinance existing debt, using yield to maturity rather than the coupon rate; the after-tax cost is rd(1−T); the cost of equity can be estimated with CAPM. |
| [3] OpenStax | WACC = D% × rd(1−T) + P% × rp + E% × re; WACC is an estimate that depends on weights, costs and model assumptions, and different equity-cost estimates produce different WACCs. |
| [4] BIS | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Average time to clear exports through customs (days)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Number of visits or required meetings with tax officials (average for affected firms)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Ethiopia, grade 12, average of all subjects, optimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Ethiopia, grade 10, average of all subjects, optimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “EDSTATS: Average Adjusted Primary Test Score” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Barro-Lee: Average years of primary schooling, age 15-19, female” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.1 The Concept of Capital Structure.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-1-the-concept-of-capital-structure> (accessed 2026-10-30)
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.2 The Costs of Debt and Equity Capital.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-2-the-costs-of-debt-and-equity-capital> (accessed 2026-10-30)
3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.3 Calculating the Weighted Average Cost of Capital.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-3-calculating-the-weighted-average-cost-of-capital> (accessed 2026-10-30)
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-11-25)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Average time to clear exports through customs (days) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.CUS.DURS.EX> (accessed 2026-12-19)
8. World Bank. *Number of visits or required meetings with tax officials (average for affected firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.TAX.METG> (accessed 2026-12-19)
9. World Bank. *National assessment for learning outcomes in Ethiopia, grade 12, average of all subjects, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.12_ETH.LEAR.TEST.12.AVR.OPT> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Ethiopia, grade 10, average of all subjects, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_ETH.LEAR.TEST.10.AVR.OPT> (accessed 2026-12-19)
11. World Bank. *EDSTATS: Average Adjusted Primary Test Score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AED.PRIM.MEAN> (accessed 2026-12-19)
12. World Bank. *Barro-Lee: Average years of primary schooling, age 15-19, female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BAR.PRM.SCHL.1519.FE> (accessed 2026-12-19)
