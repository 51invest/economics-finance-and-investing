---
lang: en
title: "Cash-Flow Valuation: A Research Process"
slug: cash-flow-valuation-research-process
summary: "Estimate a value range from future free cash flow, a discount rate and a terminal value: rebuild base cash flow, discount each year, then sensitize; all example numbers are hypothetical."
---


> By the end of this article, you can discount a company's forecast free cash flow into today's value and say how the terminal value, discount rate, and perpetual growth each move the estimate.

## Problem and output

Cash-flow valuation uses the present-value result of discounted cash flows (DCF) to price the free cash a business can distribute in the future; the definitions and basic formulas for present value and discounting belong to the present value and discounted cash flows article (FIN-011) and are not repeated here — this article covers the applied process. It answers two questions: what does the current price imply, and what would I pay? The output is not a target price but a value range, a list of key assumptions, a sensitivity table and falsification conditions. It does not forecast short-term price moves, and it does not replace an understanding of the business model.

## Inputs and data requirements

5 to 10 years of statements and notes; operating cash flow, capex, working capital, tax, debt, cash and diluted shares; documented sources for the discount rate and terminal growth; at least one conservative case. The discount rate should show its parts: risk-free rate, risk premium, cost of debt and weights. Use one currency and unit, align the price and statements to the same date, and use the latest diluted share count. Keep data gaps visible; do not fill them forward without a stated basis.

## Assumptions

The example company is hypothetical, with all amounts in one hypothetical currency unit (no specific currency is intended): base free cash flow (FCF) of 100, five-year growth of 10%, 10%, 8%, 6% and 4%, terminal growth of 2.5%, and a discount rate of 9%; net debt is 200 (debt 400 less cash 200), with 100 shares. Cash flows arrive at year-end; capex is already deducted from operating cash flow; the discount rate and growth rates are nominal. The example has no mid-period switch or loss-making years. If FCF is negative, financing and going-concern issues must be resolved first.

## Steps

1. Rebuild base FCF as `operating cash flow - capex`; remove one-off working-capital swings. Cash flow is related to but not the same as net income, and the statements must be read together [1].
2. Forecast five years of FCF: 110, 121, 130.7, 138.5 and 144.1.
3. Discount each year: `PV = Σ FCF_t/(1+r)^t`; unequal multi-period flows must be discounted period by period rather than through an annuity shortcut [2]. The five-year total is about 495.
4. Terminal value is `TV = FCF5 × 1.025/(0.09 - 0.025) ≈ 2,272`, discounted at the required return together with the yearly flows [3]; its present value is about 1,477.
5. Enterprise value is about 1,972. Subtract net debt of 200 to get equity of about 1,772; divide by 100 shares for about 17.7 per share.
6. Re-run at r = 8% and 10%, which gives about 21.4 and 15.0 per share. Record the evidence for every assumption.

Scope note: this article takes free cash flow to be "operating cash flow minus capital expenditure". That is the working definition used on this site and a textbook convention; the supports of the registered sources do not state the formula word for word, so it is not a conclusion quoted from them. The terminal value uses the perpetual-growth model `FCF5 × (1 + g)/(r - g)`, also the textbook convention adopted here; the sources provide a DCF framework, not that line verbatim. Compare both with the definitions used by whichever source you follow, and if that source defines them differently, use the source definition and adjust the numbers.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-009-chain-title fig-inv-009-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-009-chain-title">Cash-Flow Valuation: A Research Process: three-stage chain</title>
    <desc id="fig-inv-009-chain-desc">Rebuild FCF: Operating cash flow minus capex; Discount: Year-by-year plus terminal value; Sensitivity: Discount rate, growth, range</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Rebuild FCF</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Operating cash flow minus capex</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Discount</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Year-by-year plus terminal value</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Sensitivity</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Discount rate, growth, range</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in Cash-Flow Valuation: A Research Process — Rebuild FCF → Discount → Sensitivity. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Interpreting the result

The terminal value is about 75% of enterprise value, so the estimate is mostly a bet on perpetuity assumptions. A 1 percentage point change in the discount rate moves value from 17.7 to 15.0 or 21.4. Lowering terminal growth to 2.0% gives about 16.6; raising it to 3.0% gives about 19.0, so g is another key switch. The 17.7 is not "true value"; it is the price equivalent of this assumption set. Break growth into volume, price, margin and reinvestment, and check that these drivers are mutually consistent.

## Failure conditions

- base cash flow is a cyclical peak or contains one-off items
- accounting profit is used as cash flow, or capex and working capital are omitted
- the discount rate is below or close to terminal growth
- terminal growth exceeds long-run nominal economic growth for a sustained period
- undiluted shares are used, or debt and cash are double-counted
- the forecast period is too short, pushing an immature business straight into terminal value
- a single point is reported without a range or sensitivity

## Verification

Rebuild FCF from five years of statements and tie it to the filings; reverse enterprise value from market cap plus net debt; test an exit multiple or a different forecast horizon; sensitize r, g and the growth path; finally, use reverse valuation to ask whether the price implies a credible growth rate (see the reverse valuation and expectations article, INV-011).

## Reproduction

The table records year, FCF, discount factor, present value, terminal value, enterprise value, net debt, equity value and value per share. Formulas: `PV = Σ FCF_t/(1+r)^t + TV/(1+r)^5`; `TV = FCF5 × (1+g)/(r-g)`. Keep the source, date and unit for every input; the calculation should be reproducible in a spreadsheet.

## Figures in plain language

The three figures separate three questions: how much the five years of cash flow are worth today, how enterprise value becomes value per share, and how the discount rate and perpetual growth each move the estimate. The numbers follow the article's illustrative assumptions.

<figure>
  <svg role="img" aria-labelledby="fig-fcf-pv-bars-title-en fig-fcf-pv-bars-desc-en" viewBox="0 0 440 260" width="100%">
    <title id="fig-fcf-pv-bars-title-en">Five years of free cash flow and their present values</title>
    <desc id="fig-fcf-pv-bars-desc-en">FCF for years 1 to 5 is 110, 121, 130.7, 138.5, and 144.1; discounted at 9%, the present values are about 100.9, 101.8, 100.9, 98.1, and 93.7. Bars use about 0.8 pixels per unit; farther cash flow is discounted more heavily.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Five-year FCF totals about 495; farther cash flow is worth less today</text>
    <rect x="60" y="38" width="12" height="10" fill="var(--accent)"/><text x="78" y="47" font-size="9" fill="var(--muted)" font-family="inherit">FCF</text>
    <rect x="130" y="38" width="12" height="10" fill="var(--gold)"/><text x="148" y="47" font-size="9" fill="var(--muted)" font-family="inherit">Present value</text>
    <line x1="40" y1="210" x2="410" y2="210" stroke="var(--border)" stroke-width="1.5"/>
    <g fill="var(--accent)" opacity="0.8">
      <rect x="55" y="122" width="18" height="88"/><rect x="130" y="113.2" width="18" height="96.8"/><rect x="205" y="105.4" width="18" height="104.6"/><rect x="280" y="99.2" width="18" height="110.8"/><rect x="355" y="94.7" width="18" height="115.3"/>
    </g>
    <g fill="var(--gold)" opacity="0.7">
      <rect x="75" y="129.3" width="18" height="80.7"/><rect x="150" y="118.6" width="18" height="81.4"/><rect x="225" y="119.3" width="18" height="80.7"/><rect x="300" y="121.6" width="18" height="78.4"/><rect x="375" y="125.1" width="18" height="74.9"/>
    </g>
    <g font-family="inherit" font-size="9.5" fill="var(--muted)" text-anchor="middle">
      <text x="74" y="228">Year 1</text><text x="149" y="228">Year 2</text><text x="224" y="228">Year 3</text><text x="299" y="228">Year 4</text><text x="374" y="228">Year 5</text>
      <text x="20" y="252" text-anchor="start">Unit: one assumed currency unit; 9% discount rate is illustrative.</text>
    </g>
  </svg>
  <figcaption>Figure 2: FCF for years 1 to 5 is 110, 121, 130.7, 138.5, and 144.1; at a 9% discount rate the present values are about 100.9, 101.8, 100.9, 98.1, and 93.7, totaling about 495. Bars use about 0.8 pixels per unit; farther cash flow is discounted more heavily. Figures are illustrative.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-valuation-bridge-title-en fig-valuation-bridge-desc-en" viewBox="0 0 440 220" width="100%">
    <title id="fig-valuation-bridge-title-en">The bridge from enterprise value to 17.7 per share</title>
    <desc id="fig-valuation-bridge-desc-en">The present value of five years of cash flow is about 495; adding the present value of terminal value, about 1,477, gives enterprise value of about 1,972. Subtract net debt of 200 to get equity value of about 1,772; divide by 100 shares to get about 17.7 per share.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">495 + 1,477 = 1,972; subtract 200 debt, divide by 100 shares</text>
    <rect x="20" y="52" width="90" height="44" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="65" y="70" font-size="8.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">PV of 5-year FCF</text>
    <text x="65" y="87" font-size="11" text-anchor="middle" fill="var(--accent)" font-family="inherit">495</text>
    <text x="116" y="80" font-size="14" fill="var(--muted)" font-family="inherit">+</text>
    <rect x="132" y="52" width="96" height="44" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="180" y="70" font-size="8.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">PV of terminal value</text>
    <text x="180" y="87" font-size="11" text-anchor="middle" fill="var(--accent)" font-family="inherit">1,477</text>
    <text x="234" y="80" font-size="14" fill="var(--muted)" font-family="inherit">=</text>
    <rect x="250" y="52" width="90" height="44" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"/>
    <text x="295" y="70" font-size="8.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Enterprise value</text>
    <text x="295" y="87" font-size="11" text-anchor="middle" fill="var(--accent)" font-family="inherit">1,972</text>
    <text x="350" y="80" font-size="14" fill="var(--muted)" font-family="inherit">−</text>
    <rect x="366" y="52" width="54" height="44" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="393" y="70" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Net debt</text>
    <text x="393" y="87" font-size="11" text-anchor="middle" fill="var(--gold)" font-family="inherit">200</text>
    <rect x="110" y="126" width="220" height="42" rx="7" fill="var(--surface)" stroke="var(--border)"/>
    <text x="220" y="144" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Equity value 1,772 ÷ 100 shares</text>
    <text x="220" y="161" font-size="13" text-anchor="middle" fill="var(--accent)" font-family="inherit">About 17.7 per share</text>
    <text x="20" y="202" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Unit: assumed currency; net debt 200, 100 shares, r=9%, g=2.5%.</text>
  </svg>
  <figcaption>Figure 3: The present value of five years of FCF is about 495; adding terminal value's present value of about 1,477 gives enterprise value of about 1,972. Subtract net debt of 200 to get equity value of about 1,772; divide by 100 shares to get about 17.7 per share. This bridge is the mechanism: enterprise value belongs to all capital providers, and only after subtracting net debt does it belong to shareholders. Unit: one assumed currency unit; figures are illustrative.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-valuation-switches-title-en fig-valuation-switches-desc-en" viewBox="0 0 440 260" width="100%">
    <title id="fig-valuation-switches-title-en">Two switches: discount rate and perpetual growth</title>
    <desc id="fig-valuation-switches-desc-en">Around a midpoint of 17.7 per share: a discount rate of 8% gives about 21.4 and 10% gives about 15.0; perpetual growth of 2.0% gives about 16.6 and 3.0% gives about 19.0. The discount rate moves value in the opposite direction from growth.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Same cash flow, a 2-point discount-rate gap moves value by about 6.4</text>
    <line x1="220" y1="36" x2="220" y2="210" stroke="var(--border)" stroke-width="1"/>
    <text x="220" y="226" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Value per share (one assumed currency unit)</text>
    <g font-family="inherit" font-size="9.5" fill="var(--text)">
      <text x="180" y="58" text-anchor="end">r = 8%</text><rect x="220" y="48" width="83" height="13" fill="var(--accent)" opacity="0.75"/><text x="310" y="58">21.4</text>
      <text x="180" y="86" text-anchor="end">r = 9%</text><rect x="220" y="76" width="69" height="13" fill="var(--muted)" opacity="0.45"/><text x="296" y="86">17.7</text>
      <text x="180" y="114" text-anchor="end">r = 10%</text><rect x="151" y="104" width="69" height="13" fill="var(--gold)" opacity="0.7"/><text x="143" y="114" text-anchor="end">15.0</text>
      <text x="180" y="146" text-anchor="end">g = 2.0%</text><rect x="155" y="136" width="65" height="13" fill="var(--gold)" opacity="0.7"/><text x="147" y="146" text-anchor="end">16.6</text>
      <text x="180" y="174" text-anchor="end">g = 2.5%</text><rect x="220" y="164" width="69" height="13" fill="var(--muted)" opacity="0.45"/><text x="296" y="174">17.7</text>
      <text x="180" y="202" text-anchor="end">g = 3.0%</text><rect x="220" y="192" width="74" height="13" fill="var(--accent)" opacity="0.75"/><text x="301" y="202">19.0</text>
    </g>
    <text x="20" y="244" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Figures are illustrative; the 17.7 midpoint is an equivalent price under these assumptions, not true value.</text>
  </svg>
  <figcaption>Figure 4: Around 17.7 per share, a discount rate of 8% gives about 21.4 and 10% gives about 15.0; perpetual growth of 2.0% gives about 16.6 and 3.0% gives about 19.0. A higher discount rate lowers value; higher growth raises it. The boundary is that these switches work only inside the given cash-flow assumptions and cannot prove true value. Figures are illustrative; 17.7 is not true value.</figcaption>
</figure>

<!-- kp-supplement:start -->
## Knowledge-point review

### discounted cash flow

**Definition**: DCF forecasts free cash flow and discounts it at the cost of capital to value the firm or equity.

**Mechanism**: Key assumptions are growth, margins, reinvestment, tax and discount rate; terminal value often dominates and needs drivers and sensitivity.

**Example**: For example, a stable consumer firm can use 3 percent perpetual growth, while a cyclical firm should use normalised earnings.

**Boundary**: DCF is not a precise answer; assumptions are sensitive, terminal value dominates and cycle peaks overvalue, and a wrong discount rate biases everything.

### dividend discount model

**Definition**: The dividend discount model discounts future dividends at the cost of equity, suited to stable dividend payers.

**Mechanism**: It has Gordon growth and multi-stage forms; payout, growth and discount rate drive value, and retained earnings must earn returns.

**Example**: For example, a stable utility is valued on 4 percent dividend growth, and mature banks often use it.

**Boundary**: The model is not universal; non-payers or unstable dividends do not fit, growth needs reinvestment, and it is highly sensitive to growth and discount rate.

### residual income

**Definition**: The residual income model adds the present value of future excess returns to book equity, where excess return is profit above the cost of equity.

**Mechanism**: It suits financial and capital-intensive firms; ROE, capital cost and book value drive value, and clean surplus matters.

**Example**: For example, banks are valued on residual income, and persistent ROE above capital cost yields value above book.

**Boundary**: Residual income is not book plus a plug; accounting conservatism, capital cost and ROE durability matter, and perpetual excess returns are easily overestimated.

### relative valuation

**Definition**: Relative valuation prices assets using peer or historical multiples such as P/E, EV/EBITDA, P/B and sales.

**Mechanism**: Multiples must match growth, risk, capital structure and accounting; peer selection, cycle and liquidity affect conclusions.

**Example**: For example, mature retail uses EV/EBITDA, high-growth software EV/sales, and banks P/B.

**Boundary**: Relative valuation is not simple cheapness; negative denominators, cycle peaks and accounting mislead, and a whole sector can be overvalued.

### sum of the parts

**Definition**: Sum-of-the-parts values each business with its appropriate method, then adjusts for headquarters costs, net debt and holding discounts.

**Mechanism**: Segments differ in growth, risk and capital needs and deserve different multiples or DCFs; synergies and tax need separate treatment.

**Example**: For example, a conglomerate with banking, property and tech units is valued separately, then head-office costs and net debt are deducted.

**Boundary**: SOTP is not simple addition; intercompany deals, capital allocation and holdco discounts matter, synergies can be overstated, and disclosure may be insufficient.

### reverse valuation

**Definition**: Reverse valuation backs out implied growth, margins, duration or discount rate from the current price to test expectations.

**Mechanism**: It turns valuation into an expectations question: what assumptions justify the price, and which are most sensitive or likely wrong.

**Example**: For example, a price implying 15 percent growth for a decade may be too high if the industry caps out.

**Boundary**: Reverse valuation is not a forecast; assumptions and terminal value dominate, expectations can include irrationality or undisclosed information, and triangulation is needed.

### scenarios and sensitivity

**Definition**: Scenario analysis sets bull, base and bear assumption sets, and sensitivity tests how single variables or key drivers change value.

**Mechanism**: Scenarios need probabilities, triggers and capital-cost shifts; sensitivity shows dependence on growth, margins, discount rate and terminal value.

**Example**: For example, rates up 100 basis points and growth down 2 points can cut valuation by 30 percent.

**Boundary**: Scenarios are not forecasts; probabilities are subjective, variables correlate and tails deviate, and stacking cases can create false precision, so key assumptions must be stated.
### Data and institutional check: free cash flow

Before using "free cash flow" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns discount rate.

Third, the institutional boundary. terminal value is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: free cash flow

Learning "free cash flow" should not stop at a definition. The real exercise is to separate it from "discount rate": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "terminal value" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of free cash flow still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind discount rate reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "free cash flow" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "discount rate" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

### Review questions: free cash flow

1. State the numerator, denominator and unit of "free cash flow" in one sentence, then explain why it is not the same metric as "discount rate".
2. Give an example where a change in "terminal value" reverses the conclusion, and name the rule that changed.
3. Find a time series and show how seasonal adjustment, base period or revision changes its direction.
4. Design a transfer test: from firm to household, or bank to fund; which parameters must be re-estimated?
5. Write a falsifiable claim: which observable signal would make you abandon this article's conclusion?

Short answers are enough, but each must leave a number, date or source location. If you cannot answer, the module is still at the noun level; if you can, you have the minimum condition for transferring the concept to new data.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (INV-M06)

This module registers 7 knowledge points: discounted cash flow; dividend discount model; residual income; relative valuation; sum of the parts; reverse valuation; scenarios and sensitivity. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- discounted cash flow (linked articles: INV-009, INV-010, INV-011, INV-012): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- dividend discount model (linked articles: INV-009, INV-010, INV-011, INV-012): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- residual income (linked articles: INV-009, INV-010, INV-011, INV-012): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- relative valuation (linked articles: INV-009, INV-010, INV-011, INV-012): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- sum of the parts (linked articles: INV-009, INV-010, INV-011, INV-012): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- reverse valuation (linked articles: INV-009, INV-010, INV-011, INV-012): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- scenarios and sensitivity (linked articles: INV-009, INV-010, INV-011, INV-012): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Valuation Sensitivity and Scenarios (INV-012), DCF Terminal-Value Assumptions: Perpetual Growth, Exit Multiples and Reinvestment (INV-067), Valuation Is Not a Number: Growth, Discount Rates and Reflexivity (INV-081).
- Required prerequisite: Earnings-Quality Analysis (INV-008).
- Related reading: The Time Value of Money (FIN-009), Building an Investment Research Process (INV-005), Earnings-Quality Analysis (INV-008).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. **Concept.** Why does a high terminal-value share make the estimate less reliable?
2. **Calculation.** With the example, what are third-year FCF and its present value?
3. **Applicability.** If base FCF is a cyclical peak, what should you do first?
4. In 100 words, state the core metric in "Cash-Flow Valuation: A Research Process", including its denominator and unit.
5. Write "free cash flow" and "discount rate" as observable variables and name the time gap between them.
6. Find one rule change in "terminal value" and explain how it changes sample coverage.
7. In "Cash-Flow Valuation: A Research Process": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Cash-Flow Valuation: A Research Process": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Cash-Flow Valuation: A Research Process": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Three-sentence explanation.** Explain the central conclusion of "Cash-Flow Valuation: A Research Process" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
11. In "Cash-Flow Valuation: A Research Process": **Source comparison.** Compare source [1], Beginners' Guide to Financial Statement, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
12. **Source check (advanced).** In "Cash-Flow Valuation: A Research Process", which claim does registered core source [1] ("Beginners' Guide to Financial Statement") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Earnings-Quality Analysis (INV-008). Using the core concepts of "Cash-Flow Valuation: A Research Process", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Most value comes from assumptions after year 5, so small changes in terminal growth or the discount rate are amplified.

**2.** FCF3 = 130.7; PV = 130.7/1.09³ ≈ 100.9.

**3.** Normalize first: use mid-cycle margins, maintenance capex and normal working capital to rebuild base FCF, then run scenarios.

**12.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "Beginners' Guide to Financial Statement" (https://www.sec.gov/about/reports-publications/investorpubsbegfinstmtguide, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Earnings-Quality Analysis (INV-008). In light of the article's core idea: Example: For example, a stable consumer firm can use 3 percent perpetual growth, while a cyclical firm should use normalised earnings. Also state the boundary or counterexample: Example: For example, a stable consumer firm can use 3 percent perpetual growth, while a cyclical firm should use normalised earnings. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-009-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | The guide states that a cash flow statement can tell you whether the company generated cash, that it must be read with the income statement and balance sheet, and that cash flow is related to but not the same as net income. |
| [2] OpenStax | The section explains that unequal multiple cash flows must be discounted period by period according to timing and cannot use annuity shortcuts; a timeline and per-period discounting are the basis for reproducing a cash-flow valuation. |
| [3] OpenStax | The section presents a DCF framework that discounts each period's cash flow and a terminal value at the required return, explains the roles of terminal value, discount rate and growth, and discusses the model's advantages and limitations. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] FINRA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “B-READY: Market Competition Pillar 3: Implementation of Key Services Promoting Market Competition” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, UNICEF to Niger (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, UNESCO to Afghanistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, JICA to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, International NGOs to Laos (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Securities and Exchange Commission. “Beginners' Guide to Financial Statement.” <https://www.sec.gov/about/reports-publications/investorpubsbegfinstmtguide> (accessed 2026-10-30)
2. OpenStax. “Principles of Finance 2e, 9.1 Timing of Cash Flows.” <https://openstax.org/books/principles-finance-2e/pages/9-1-timing-of-cash-flows> (accessed 2026-10-30)
3. OpenStax. “Principles of Finance 2e, 11.3 Discounted Cash Flow (DCF) Model.” <https://openstax.org/books/principles-finance-2e/pages/11-3-discounted-cash-flow-dcf-model> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
7. World Bank. *B-READY: Market Competition Pillar 3: Implementation of Key Services Promoting Market Competition — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.MC.P3> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, UNICEF to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.10_NER.TOTA.AID.UNICEF> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, UNESCO to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.11_AFG.TOTA.AID.UNESCO> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, JICA to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.11_ETH.TOTA.AID.JICA> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, International NGOs to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.11_LAO.TOTA.AID.INGOS> (accessed 2026-12-19)
