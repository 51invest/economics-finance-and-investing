---
lang: en
title: The Time Value of Money
slug: time-value-of-money
summary: Cash flows at different dates cannot be added directly; compounding moves value forward and discounting brings it back to today.
---


## Problem and output

CNY 1,000 today and CNY 1,000 in three years are not the same thing. Every monetary figure in this article is stated in Chinese yuan (CNY), matching the Chinese version, and all rates are per annum unless another frequency is named. Today’s money can be invested, consumed, or kept as an option; future money requires waiting and carries uncertainty. Time-value methods convert cash flows to a common date so that investments, loans, savings and projects can be compared. The output is usually a present value, future value, annuity present value or net present value (NPV), not an unqualified “total return.”

## Inputs and data requirements

- amount, sign and date of each cash flow;
- the interest or discount rate and whether it is annual, monthly or effective annual;
- compounding frequency and convention;
- horizon, currency and whether the cash flows are certain;
- taxes, fees, inflation and credit-risk adjustments.

The rate must match the cash-flow frequency: an annual rate for annual cash flows, a monthly rate for monthly cash flows. Nominal annual and effective annual rates are not interchangeable.

Compounding grows a sum on interest already earned, and discounting converts a future cash flow into a present value; this article treats the two as opposite directions of one time-value relation. OpenStax 1.8 separately explains that more time produces more compounding, and that market value can be understood by discounting expected future cash flows to today [1].

## Assumptions

The basic formulas assume a constant rate over the horizon, cash flows at agreed dates, reinvestment at that rate, no taxes, fees, inflation or default differences, and certain cash flows. Real comparisons must check each assumption.

## Steps and formulas

Future value:

<div class="formula" role="math" aria-label="Future value equals present value times one plus the rate raised to n">FV = PV × (1 + r)^n</div>

Present value:

<div class="formula" role="math" aria-label="Present value equals future value divided by one plus the rate raised to n">PV = FV / (1 + r)^n</div>

Ordinary annuity present value (payment `C` at the end of each period for `n` periods):

<div class="formula" role="math" aria-label="Annuity present value equals the payment times one minus one plus the rate to the negative n, divided by the rate">PV = C × [1 - (1 + r)^(-n)] / r</div>

Net present value:

<div class="formula" role="math" aria-label="Net present value equals the sum of discounted cash flows minus the initial investment">NPV = Σ_{t=1..n} CF_t / (1 + r)^t - CF_0 (the initial investment CF_0 occurs at t = 0)</div>

For a nominal annual rate `r` compounded `m` times per year, the effective annual rate is:

<div class="formula" role="math" aria-label="Effective annual rate equals one plus the nominal rate divided by m, raised to m, minus one">EAR = (1 + r/m)^m - 1</div>

## Worked example

**Single cash flow.** Invest CNY 1,000 today at a 5% annual rate compounded annually for three years:

`FV = 1,000 × 1.05³ = 1,157.63` CNY.

Conversely, discounting CNY 1,157.63 received in three years at 5% gives `1,157.63 / 1.05³ ≈ 1,000.00` CNY (the arithmetic result is 1,000.0043). Using the unrounded future value 1,157.625 returns exactly CNY 1,000; the approximation sign reflects rounding the future value to fen - hundredths of a yuan - not a flaw in the formula.

<figure>
  <svg role="img" aria-labelledby="fig-tvm-title-en fig-tvm-desc-en" viewBox="0 0 520 200" width="100%">
    <title id="fig-tvm-title-en">Future value of CNY 1,000 at five percent a year over three years</title>
    <desc id="fig-tvm-desc-en">A timeline from year zero to year three with amounts in Chinese yuan: 1,000.00 at year zero, 1,050.00 at year one, 1,102.50 at year two, and 1,157.63 at year three. The vertical axis carries no scale; the labels state the amounts.</desc>
    <line x1="60" y1="140" x2="470" y2="140" stroke="var(--border)" stroke-width="2"></line>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="55" y="165">0</text>
      <text x="180" y="165">1</text>
      <text x="305" y="165">2</text>
      <text x="430" y="165">3 years</text>
    </g>
    <g stroke="var(--accent)" stroke-width="2">
      <line x1="60" y1="135" x2="60" y2="100"></line>
      <line x1="185" y1="135" x2="185" y2="100"></line>
      <line x1="310" y1="135" x2="310" y2="100"></line>
      <line x1="435" y1="135" x2="435" y2="100"></line>
    </g>
    <g fill="var(--accent)" font-size="11" font-family="inherit">
      <text x="30" y="88">1,000.00</text>
      <text x="155" y="88">1,050.00</text>
      <text x="280" y="88">1,102.50</text>
      <text x="405" y="88">1,157.63</text>
    </g>
  </svg>
  <figcaption>Figure 1: Growth of CNY 1,000 at a 5% annual compound rate. Amounts on the timeline are in Chinese yuan. The figure shows the compounding assumption, not actual investment returns or inflation.</figcaption>
</figure>

**Annuity.** Receive CNY 100 at the end of each year for three years, discounted at 5%:

`PV = 100 × [1 - 1.05⁻³] / 0.05 ≈ 272.32` CNY. The undiscounted total is CNY 300, so the CNY 27.68 difference between CNY 300 and the present value of CNY 272.32 is the cost of waiting at a 5% discount rate.

**Net present value.** Invest CNY 1,000 and receive CNY 400 at the end of each of three years, discounted at 5%:

`NPV = -1,000 + 400/1.05 + 400/1.05² + 400/1.05³ ≈ 89.30` CNY (this article signs outflows negative and inflows positive; "pay" below means an outflow and "receive" an inflow, not two different conventions).

A positive NPV means the present value of the project at a 5% required return exceeds its initial cost. It does not mean the project is risk-free or that the realized return will be exactly 5%.

**Compounding frequency.** A 12% nominal annual rate compounded monthly has an effective annual rate of `(1 + 0.12/12)^12 - 1 ≈ 12.68%`, above the nominal 12%. Products must be compared on a consistent basis.

The calculations here are tools, not verdicts: OpenStax describes financial tools as helping people make consistent and repeatable decisions [2]; applying them to compare time, risk and value is this article's framing.

## Interpreting the result

- Present value falls as the discount rate rises; longer horizons are more sensitive.
- Future value rises with the rate and horizon; more frequent compounding usually raises the effective annual rate.
- Positive NPV means the project adds value under the given rate and cash-flow assumptions; negative NPV means it fails the required return.
- Do not compare nominal cash-flow totals; timing, risk and financing costs must be included.

## Failure conditions

- Uncertain or decision-dependent cash flows can make a single discount rate hide risk differences; the textbook remedy is to raise or lower the rate used to discount the project’s cash flows according to their riskiness[3].
- A discount rate that does not match cash-flow risk can overstate or understate value.
- Comparing projects with different horizons, scale or risk by NPV alone can mislead; add return, payback or risk-adjusted measures.
- Internal rate of return (IRR) may have no single solution: the textbook condition is negative cash flows in more than one period, which makes the NPV profile cross the axis twice and gives two rates at which NPV equals zero[4]; IRR also converts cash flows into percentages and ignores the size or scale of projects, so projects of different scale cannot be compared with it directly[4].
- Negative rates are mathematically possible; the intuition that money always grows over time fails.
- Ignoring taxes, fees, inflation, liquidity and reinvestment risk can change the conclusion.

## Verification and reproduction

1. Write down every cash flow with its date and sign.
2. Match the rate and cash-flow frequency; state nominal or effective.
3. Compute with the formulas and check against a timeline or table.
4. Change the discount rate, horizon or growth assumption to test robustness.
5. Report assumptions, units, currency and uncertainty; do not present only the final number.

<!-- kp-supplement:start -->
## Knowledge-point review

### simple and compound interest

**Definition**: Simple interest accrues only on principal, while compound interest adds accrued interest to principal for future accrual.

**Mechanism**: Compound terminal value is principal times one plus the rate raised to the number of periods; more frequent compounding raises the effective annual rate.

**Example**: For example, 100 yuan at 5 percent gives 110 under simple interest after two years and 110.25 under annual compounding, with the gap widening over time.

**Boundary**: Compounding is not a natural law; negative rates, taxes, fees and cash-flow timing change results, and high-frequency compounding adds little over short horizons.

### present and future value

**Definition**: Present value discounts future cash flows to today at a discount rate; future value compounds today's money forward.

**Mechanism**: The two are inverses; the discount rate reflects opportunity cost, risk and inflation, and cash-flow timing must match the rate convention.

**Example**: For example, 105 yuan a year away at a 5 percent discount rate is worth about 100 today; higher risk raises the rate and lowers the value.

**Boundary**: Present value is not a certain price; discount-rate choice embeds judgement, distant cash flows are highly sensitive, and taxes and liquidity also matter.

### annuities

**Definition**: An annuity is a series of equal cash flows at regular intervals, including ordinary, annuity-due, perpetuity and growing versions.

**Mechanism**: Ordinary annuity present value uses an annuity factor; a perpetuity divides cash flow by the discount rate, and a growing perpetuity subtracts growth from the rate.

**Example**: For example, 100 yuan at each year-end for three years at a 5 percent discount rate is worth about 272.32 today.

**Boundary**: Annuity formulas assume fixed cash flows, regular intervals and a constant rate; a growing perpetuity requires growth below the discount rate or the value diverges.

### discounted cash flow and rate conversion

**Definition**: Discounted cash flow discounts cash flows at different dates to one present value for valuation and capital budgeting.

**Mechanism**: Rate conversion standardises nominal, real, effective and continuous rates; NPV is present value minus initial outlay, and IRR sets NPV to zero.

**Example**: For example, a 100 yuan project returning 110 next year at an 8 percent rate has an NPV of about 1.85 yuan.

**Boundary**: DCF is sensitive to horizon, terminal value and discount rate; IRR assumes reinvestment and can have multiple solutions, and rate conversion must match cash-flow frequency.
### Data and institutional check: time value of money

Before using "time value of money" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns compounding.

Third, the institutional boundary. present value and discounting is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: time value of money

Learning "time value of money" should not stop at a definition. The real exercise is to separate it from "compounding": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "present value and discounting" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of time value of money still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind compounding reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "time value of money" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "compounding" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

### Review questions: time value of money

1. State the numerator, denominator and unit of "time value of money" in one sentence, then explain why it is not the same metric as "compounding".
2. Give an example where a change in "present value and discounting" reverses the conclusion, and name the rule that changed.
3. Find a time series and show how seasonal adjustment, base period or revision changes its direction.
4. Design a transfer test: from firm to household, or bank to fund; which parameters must be re-estimated?
5. Write a falsifiable claim: which observable signal would make you abandon this article's conclusion?

Short answers are enough, but each must leave a number, date or source location. If you cannot answer, the module is still at the noun level; if you can, you have the minimum condition for transferring the concept to new data.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: simple and compound interest, present and future value, annuities

| Check | Question | Failure signal |
| --- | --- | --- |
| simple and compound interest | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| present and future value | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| annuities | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Review question

Give “simple and compound interest”, “present and future value”, “annuities” to two readers unfamiliar with the topic and ask each for one observable proxy and one counterexample. If their proxies point to different objects, the definition is not yet operational; if neither can produce a counterexample, the boundary is not understood. Review is not a vote; it tests whether the conclusion can be rebuilt independently.

### Point-by-point knowledge check (FIN-M08)

This module registers 4 knowledge points: simple and compound interest; present and future value; annuities; discounted cash flow and rate conversion. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- simple and compound interest (linked articles: FIN-009, FIN-010, FIN-011): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- present and future value (linked articles: FIN-009, FIN-010, FIN-011): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- annuities (linked articles: FIN-009, FIN-010, FIN-011): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- discounted cash flow and rate conversion (linked articles: FIN-009, FIN-010, FIN-011): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: The Time Value of Money: Advanced Topic on "Simple and Compound Interest" and "Present and Future Value" (FIN-066).
The present-value mechanics are defined in "Present Value and Discounted Cash Flows" (FIN-011); the simple-versus-compound conversion is in "Simple and Compound Interest" (FIN-010); the nominal-versus-real, pre-tax-versus-after-tax and annualization conventions are in Interest-Rate Types and Conventions (FIN-012). All three share the same hypothetical teaching assumptions.
- Background: [5] CFA Institute; used only to check the concept and institutional convention, not to replace numbers in the body.
- Background entry points: [6][7]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">The Time Value of Money: mechanism chain</title>
    <desc id="fig-batch-chain-desc">The Time Value of Money — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The Time Value of Money: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Cash flows at</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">different dates…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Cash flows at</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">different dates</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cannot be added</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">directly;</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">compounding…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Verification and reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Verification and</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">reproduction: 1.…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Verification</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and reproduction</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">: 1.</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">amount, sign and</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">date of each…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">amount, sign</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and date of</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">each cash flow;</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the interest or</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">discount rate…</text>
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
  <figcaption>Figure 2: The Time Value of Money — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">The Time Value of Money: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The Time Value of Money: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Uncertain or decision-depend</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ent cash flows can make a</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">single discount rate hide</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">risk differences; the…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">CNY 1,000 today and CNY</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1,000 in three years are</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not the same thing.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: The Time Value of Money — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">The Time Value of Money: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The Time Value of Money: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Cash flows at</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">different dates…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Uncertain or</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">risk-dependent cash…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">CNY 1,000 today and CNY 1,000</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">in three years are not the same…</text>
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
  <figcaption>Figure 4: The Time Value of Money — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Present value.** What is the present value of 1,157.63 received in three years at a 5% annual discount rate?
2. **Frequency.** A 12% nominal annual rate compounded monthly has what effective annual rate? Why is it above 12%?
3. **Project comparison.** Two projects require the same initial investment and have NPVs of 100 and 200, but the second is riskier. Can you simply choose the second? What else is needed?
4. **Source check (advanced).** In "The Time Value of Money", which claim does registered core source [1] ("Principles of Finance 2e, 1.8 Concepts of Time and Value") support? State the claim and give two checks for the source's currency and definition.
5. **Cross-article synthesis (advanced).** The Related section notes: The present-value mechanics are defined in "Present Value and Discounted Cash Flows" (FIN-011); the simple-versus-compound conversion is in "Simple and Compound Interest" (FIN-010); the nominal-versus-real, pre-tax-vers…. Using the core concepts of "The Time Value of Money", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
6. **Key-point check.** In "The Time Value of Money", what is the definition of the knowledge point "simple and compound interest", and what mechanism does it describe?
7. **Boundary check.** How does "The Time Value of Money" describe the boundary of the knowledge point "simple and compound interest"? Give one example or counterexample from the article.
8. **Key-point check.** In "The Time Value of Money", what is the definition of the knowledge point "present and future value", and what mechanism does it describe?
9. **Boundary check.** How does "The Time Value of Money" describe the boundary of the knowledge point "present and future value"? Give one example or counterexample from the article.
10. **Key-point check.** In "The Time Value of Money", what is the definition of the knowledge point "annuities", and what mechanism does it describe?
11. **Boundary check.** How does "The Time Value of Money" describe the boundary of the knowledge point "annuities"? Give one example or counterexample from the article.

<details>
<summary>Suggested answers</summary>

**1.** `1,157.63 / 1.05³ ≈ 1,000.00`; using the unrounded 1,157.625 gives exactly 1,000.

**2.** `(1 + 0.12/12)^12 - 1 ≈ 12.68%`. Monthly compounding lets interest earn interest within the year, so the effective rate exceeds the nominal rate.

**3.** No. Compare risk, cash-flow uncertainty, horizon, financing conditions and capital constraints, and adjust the discount rate to the riskiness of the cash flows where appropriate[3]. Scenario analysis is this article’s own addition; neither 16.2 nor 16.3 uses the term.

**4.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 1.8 Concepts of Time and Value" (https://openstax.org/books/principles-finance-2e/pages/1-8-concepts-of-time-and-value, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**5.** Reference answer: The present-value mechanics are defined in "Present Value and Discounted Cash Flows" (FIN-011); the simple-versus-compound conversion is in "Simple and Compound Interest" (FIN-010); the nominal-versus-real, pre-tax-versus-after-tax and ann…. In light of the article's core idea: Example: For example, 100 yuan at 5 percent gives 110 under simple interest after two years and 110.25 under annual compounding, with the gap widening over time. Also state the boundary or counterexample: Example: For example, 100 yuan at 5 percent gives 110 under simple interest after two years and 110.25 under annual compounding, with the gap widening over time. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**6.** Reference answer — Definition: Simple interest accrues only on principal, while compound interest adds accrued interest to principal for future accrual. Mechanism: Compound terminal value is principal times one plus the rate raised to the number of periods; more frequent compounding raises the effective annual rate.

**7.** Reference answer — Boundary: Compounding is not a natural law; negative rates, taxes, fees and cash-flow timing change results, and high-frequency compounding adds little over short horizons. Example: For example, 100 yuan at 5 percent gives 110 under simple interest after two years and 110.25 under annual compounding, with the gap widening over time.

**8.** Reference answer — Definition: Present value discounts future cash flows to today at a discount rate; future value compounds today's money forward. Mechanism: The two are inverses; the discount rate reflects opportunity cost, risk and inflation, and cash-flow timing must match the rate convention.

**9.** Reference answer — Boundary: Present value is not a certain price; discount-rate choice embeds judgement, distant cash flows are highly sensitive, and taxes and liquidity also matter. Example: For example, 105 yuan a year away at a 5 percent discount rate is worth about 100 today; higher risk raises the rate and lowers the value.

**10.** Reference answer — Definition: An annuity is a series of equal cash flows at regular intervals, including ordinary, annuity-due, perpetuity and growing versions. Mechanism: Ordinary annuity present value uses an annuity factor; a perpetuity divides cash flow by the discount rate, and a growing perpetuity subtracts growth from the rate.

**11.** Reference answer — Boundary: Annuity formulas assume fixed cash flows, regular intervals and a constant rate; a growing perpetuity requires growth below the discount rate or the value diverges. Example: For example, 100 yuan at each year-end for three years at a 5 percent discount rate is worth about 272.32 today.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-009-01"></div>

<div data-photo="PH-FIN-009-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Section 1.8 explains that a longer investment horizon produces more compounding and a higher future value, and that market value can be understood by discounting expected future cash flows to today; the page does not state a formula-level inverse relation between compounding and discounting, which is this article's summary. |
| [2] OpenStax | The page says financial tools help people make consistently good and repeatable decisions; it does not limit that role to the three dimensions of time, risk and value, which is this article's framing. |
| [3] OpenStax | NPV criterion and risk adjustment, verbatim: "the discount rate used to discount future cash flows to the present can be increased or decreased to adjust for the riskiness of the project’s cash flows."; positive-NPV projects are accepted and negative-NPV projects rejected. The page never uses the adjective risk-adjusted and does not discuss multiple IRRs or scenario analysis. |
| [4] OpenStax | Two limits of IRR, verbatim: "Another disadvantage of using the IRR method is that there may not be a single mathematical solution to an IRR problem. This can happen when negative cash flows occur in more than one period in the project.", illustrated with the (−350, 950, −620) million example because "Because the NPV profile line crosses the horizontal axis twice, there are two IRRs. In other words, there are two interest rates at which NPV equals zero."; on scale, "The IRR converts the cash flows to percentages and ignores differences in the size or scale of projects.". The page never uses the adjective risk-adjusted. |
| [5] CFA Institute | Background and institutional entry point only; used to check the historical origin or official convention behind the concept. Numbers in the body still follow the original sources. |
| [6] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [8] World Bank | The World Bank World Development Indicators series “Broad money (current LCU)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid for total education, disbursed (up to present year) and scheduled (next years), aggregation of reporting donors (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid for basic education, disbursed (up to present year) and scheduled (next years), aggregation of reporting donors (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Present value of external debt (% of exports of goods, services and primary income)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Present value of external debt (% of GNI)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | The World Bank Open Data indicator “Self-Employed (%), Female” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “1.8 Concepts of Time and Value.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/1-8-concepts-of-time-and-value> (accessed 2026-10-30)

2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “1 Why It Matters.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/1-why-it-matters> (accessed 2026-10-30)

3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “16.2 The Net Present Value (NPV) Method.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/16-2-net-present-value-npv-method> (accessed 2026-11-03)

4. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “16.3 The Internal Rate of Return (IRR) Method.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/16-3-internal-rate-of-return-irr-method> (accessed 2026-11-03)
5. CFA Institute. *Time Value of Money*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings/time-value-money> (accessed 2026-11-25)
6. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
7. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
8. World Bank. *Broad money (current LCU) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FM.LBL.BMNY.CN> (accessed 2026-12-19)
9. World Bank. *International aid for total education, disbursed (up to present year) and scheduled (next years), aggregation of reporting donors (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1_TOTAL.EDU.AID> (accessed 2026-12-19)
10. World Bank. *International aid for basic education, disbursed (up to present year) and scheduled (next years), aggregation of reporting donors (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2_BASIC.EDU.AID> (accessed 2026-12-19)
11. World Bank. *Present value of external debt (% of exports of goods, services and primary income) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.DOD.PVLX.EX.ZS> (accessed 2026-12-19)
12. World Bank. *Present value of external debt (% of GNI) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.DOD.PVLX.GN.ZS> (accessed 2026-12-19)
13. World Bank. *Self-Employed (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.SelfEmp.All> (accessed 2026-12-19)
