---
lang: en
title: Present Value and Discounted Cash Flows
slug: present-value-and-discounted-cash-flows
summary: >-
  Present value converts future cash flows to today at a discount rate, and
  discounted cash flow sums those present values; the rate, timing and cash-flow
  assumptions jointly determine the result.
---

## Definition

Present value (PV) is the value today of a future cash flow at an appropriate discount rate. Discounted cash flows (DCF) discounts each flow and sums them; net present value (NPV) is that sum minus the initial investment. The discount rate prices time and risk and must be chosen.

## Intuition

105 in one year is worth 100 today at 5% (currency assumed; state it when using real figures), because 100 invested for one year becomes 105. A project costing 1,000 today and returning 300, 400 and 500 over three years must discount all three flows first.

## Formal expression

Single-period and multi-period present value:

<div class="formula" role="math" aria-label="Present value equals cash flow at t divided by one plus the rate to the t">PV = CF_t / (1 + r)^t</div>

<div class="formula" role="math" aria-label="Present value equals the sum over periods one to n of cash flows divided by one plus the rate to the t">PV = Σ_{t=1..n} CF_t / (1 + r)^t</div>

Net present value:

<div class="formula" role="math" aria-label="Net present value equals the sum over periods one to n of discounted cash flows minus the initial investment">NPV = Σ_{t=1..n} CF_t / (1 + r)^t - CF_0 (the initial investment CF_0 occurs at t = 0)</div>

Ordinary annuity:

<div class="formula" role="math" aria-label="Annuity present value equals the payment times one minus one plus the rate to the negative n, divided by the rate">PV = C × [1 - (1 + r)^(-n)] / r</div>

Here `CF_t` is the cash flow at `t` in currency (inflows positive, outflows negative), `r` is the discount rate per period as a decimal, `n` is periods and `C` is a level cash flow. `CF_0` is the initial investment entered as a positive cost, which is why the formula subtracts it; if the sign convention is applied to every flow, the t = 0 entry is `-CF_0` and the two writings give the same result. Match nominal flows with nominal rates and real flows with real rates; align periods and timing. All amounts here are teaching assumptions; state the currency and units when applying this to real projects. This article writes NPV as the sum of present values minus CF_0 (CF_0 carried as a positive cost), keeping the t = 0 negative-sign form only as an equivalent note; that convention is this article's editorial ruling dated 3 November 2026, and whether it becomes a site-wide convention is to be settled by an article-by-article check before publication.

Present value is the reverse of future value: 127.63 received five years from now at 5% is worth 100 today, and unless the rate is negative a present value is smaller than its future value (OpenStax) [1].

## Conditions and limits

1. **Cash flows and rate must match.** Nominal or real, pre-tax or after-tax, currency and period must align.
2. **The formulas carry one `r`, so the rate is assumed flat across periods.** This is the same basic assumption as in the time value of money article (FIN-009); when a term structure or a changing rate applies, each period needs its own rate, which the examples here do not cover.
3. **Timing must be explicit.** End-of-period and beginning-of-period flows differ by one period; an annuity due equals an ordinary annuity times `(1 + r)`.
4. **The rate reflects risk and opportunity cost.** A risk-free rate on risky flows overstates present value.
5. **Negative rates can make PV exceed FV.** The formula works, but the intuition changes.
6. **DCF is sensitive to long-horizon assumptions.** Terminal value, growth and capital expenditure can dominate.
7. **With uncertain cash flows, a single-scenario NPV is conditional.** Use scenarios or sensitivity analysis.

An ordinary annuity can be discounted in one step, PV = C × [1 − (1 + r)^(−n)] / r, with an annuity due multiplied by (1 + r); uneven cash flows cannot use the annuity formula and are discounted period by period, as in the textbook case of five uneven withdrawals at 6% [2][3].

## Worked example

All figures are hypothetical teaching amounts; state the currency when applying them to real products.

**Single sum.** Discounting reverses compounding: 1,157.63 received in three years at `r = 5%` gives `PV = 1,157.63 / 1.05³ ≈ 1,000` (`1.05³ = 1.157625`; the rounded future value reverses to 1,000.0043, hence the approximation sign) [1]. The growth path of the same amount is the worked example in the time value of money article (FIN-009) and is not repeated here — only the discounting conclusion is used.

**Unequal flows.** `CF_1 = 300`, `CF_2 = 400`, `CF_3 = 500`, `r = 5%`:

`PV = 300/1.05 + 400/1.05² + 500/1.05³ = 285.71 + 362.81 + 431.92 = 1,080.44`.

With an initial investment `CF_0 = 1,000` (a positive cost), `NPV = 1,080.44 - 1,000 = 80.44`, positive. The 1,080.44 is the sum of the present values after each is rounded to fen; summing the unrounded values gives 1,080.448, which rounds to 1,080.45, so the 0.01 difference comes from per-item rounding.

**Sensitivity.** At 4%, `PV = 1,102.78` and `NPV = 102.78`; at 6%, `PV = 1,058.83` and `NPV = 58.83`. A higher rate lowers PV.

**Annuity.** 100 at the end of each year for three years at 5% has a present value of about 272.32; the period-by-period check belongs to the time value of money article (FIN-009) and is not repeated, so only the ordinary-versus-due difference (exercise 3) is drawn from it here [2].

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-dcf-title-en fig-dcf-desc-en" viewBox="0 0 520 210" width="100%">
    <title id="fig-dcf-title-en">Present value of three unequal cash flows</title>
    <desc id="fig-dcf-desc-en">Cash flows of 300, 400 and 500 in years one to three, discounted at five percent to 285.71, 362.81 and 431.92, totaling 1,080.44. Bar heights are drawn to a scale of 0.16 pixels per unit from a zero baseline.</desc>
    <line x1="60" y1="150" x2="480" y2="150" stroke="var(--border)" stroke-width="2"></line>
    <g fill="var(--muted)" font-size="11" font-family="inherit" text-anchor="middle">
      <text x="60" y="172">0</text>
      <text x="180" y="172">1</text>
      <text x="300" y="172">2</text>
      <text x="420" y="172">3 years</text>
    </g>
    <g stroke="var(--accent)" stroke-width="2">
      <line x1="180" y1="145" x2="180" y2="97"></line>
      <line x1="300" y1="145" x2="300" y2="81"></line>
      <line x1="420" y1="145" x2="420" y2="65"></line>
    </g>
    <g fill="var(--accent)" font-size="11" font-family="inherit" text-anchor="middle">
      <text x="180" y="89">300</text>
      <text x="300" y="73">400</text>
      <text x="420" y="57">500</text>
      <text x="180" y="190" fill="var(--muted)">285.71</text>
      <text x="300" y="190" fill="var(--muted)">362.81</text>
      <text x="420" y="190" fill="var(--muted)">431.92</text>
    </g>
  </svg>
  <figcaption>Figure 1: Three cash flows and their present values at 5% (teaching assumption, not a real project). Bar heights are strictly proportional to the amounts (0.16 px per unit: 300 to 48, 400 to 64, 500 to 80), and the baseline is zero; the muted figures underneath are the discounted present values.</figcaption>
</figure>

Table 1: Discounted cash-flow calculation (currency units, teaching assumption; present value = cash flow ÷ accumulation factor)

| Year | Cash flow | Accumulation factor `(1 + r)^t` | Present value |
| ---: | ---: | ---: | ---: |
| 1 | 300 | 1.0500 | 285.71 |
| 2 | 400 | 1.1025 | 362.81 |
| 3 | 500 | 1.157625 | 431.92 |
| **Total** | **1,200** | — | **1,080.44** |

## Diagram: a higher discount rate thins the margin

<figure id="figure-pv-sensitivity">
  <svg role="img" aria-labelledby="fig-pv-sensitivity-title-en fig-pv-sensitivity-desc-en" viewBox="0 0 380 300" width="100%">
    <title id="fig-pv-sensitivity-title-en">The same project's NPV falls as the discount rate rises</title>
    <desc id="fig-pv-sensitivity-desc-en">The same cash flows of 300, 400 and 500 with an initial outlay of 1,000. At 4% the NPV is 102.78, at 5% it is 80.44, and at 6% it is 58.83; bar height is 1.2 pixels per unit and the zero line means the outlay is exactly recovered.</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">A higher discount rate thins the margin</text>
    <text x="20" y="43" font-size="9.5" fill="var(--muted)" font-family="inherit">Same cash flows: 300 / 400 / 500; initial outlay 1,000</text>
    <line x1="60" y1="230" x2="340" y2="230" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="95" y="106.7" width="46" height="123.3" fill="var(--accent)" opacity="0.85"/>
    <rect x="190" y="133.5" width="46" height="96.5" fill="var(--accent)" opacity="0.7"/>
    <rect x="285" y="159.4" width="46" height="70.6" fill="var(--accent)" opacity="0.52"/>
    <g fill="var(--text)" font-size="9.4" font-weight="650" text-anchor="middle" font-family="inherit">
      <text x="118" y="99">NPV 102.78</text>
      <text x="213" y="126">NPV 80.44</text>
      <text x="308" y="152">NPV 58.83</text>
    </g>
    <g fill="var(--muted)" font-size="9.5" text-anchor="middle" font-family="inherit">
      <text x="118" y="250">rate 4%</text>
      <text x="213" y="250">5%</text>
      <text x="308" y="250">6%</text>
      <text x="60" y="222">0</text>
    </g>
    <line x1="118" y1="112" x2="308" y2="165" stroke="var(--down)" stroke-width="1.2" stroke-dasharray="4 4"/>
    <text x="190" y="276" font-size="9.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">PV 1,102.78 / 1,080.44 / 1,058.83; NPV = PV − 1,000</text>
    <text x="190" y="292" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">Only the rate moves; zero means the outlay is recovered.</text>
  </svg>
  <figcaption>Figure 2: with the same cash flows of 300, 400 and 500 and an initial outlay of 1,000, raising the rate from 4% to 6% lowers PV from 1,102.78 to 1,080.44 and then 1,058.83, and NPV from 102.78 to 80.44 and 58.83. Bars are proportional to NPV; figures are teaching assumptions.</figcaption>
</figure>

## Common misconceptions

- **A higher discount rate raises present value.** No: the denominator grows, so PV falls.
- **Present value is book value or market price.** No: it is calculated from stated cash flows and a rate.
- **One rate fits every cash flow.** No: risk, timing, currency and taxes may require different rates.
- **Positive NPV guarantees a profit.** No: it meets the required return only under the assumptions.

### Decision sheet: present value, discounting and discounted cash flows on one table

This reconciliation sheet does not start with “worth it” or “not worth it”. Ask when the cash flows occur, who bears which risk, and whether “present value” and “discounting” share the same scope. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

The first line is present value: nominal or real, before or after tax, annualised or period value? Is the denominator principal, assets or income? “treating correlation as causation” often comes from mixing two denominators. Write the interest basis, the fee convention and the start date before comparing yields.

The second line is the transmission from discounting to discounted cash flows: fees, tenor, liquidity or credit conditions change one cash flow first, then the result. Order the statement by date, not by percentage; cash arriving today and cash arriving in two days can be two different trades.

FIN-011: The third line is the worked example: copy the dates, amounts, interest basis and fee convention into one cash-flow table and recompute, then change one parameter to see whether the terminal value flips. If a cent is missing, find the date it belongs to; if the fee is charged on the gross balance rather than deducted from the net rate, the terminal value will be lower still.

FIN-011: The fourth line is the refutation: if the fee is charged on assets, the tenor is shortened, the credit spread widens or the liquidity discount grows, does the conclusion reverse? The switch point is the product boundary, not a slogan about the long run.

FIN-011: Put taxes and rights back in. Tax changes the ranking, fees change the terminal value, and early redemption, penalties and guarantees change executability. On one statement, nominal yield, after-tax yield and redemption value must be separate lines.

FIN-011: If only one line can survive, keep the date and amount of the discounted cash flows cash flow: when it comes in, when it goes out, and who bears the loss first. Compress the rest, but not this line; it decides whether the trade can actually be executed.

FIN-011: This sheet is not a one-off exercise. Whenever a new number appears, return to the present value or discounted cash flows cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

FIN-011: When archiving the sheet for “Present Value and Discounted Cash Flows”, write the present value and discounted cash flows headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

FIN-011: How to use the source: see the full citation at the end of the article. It supports the product definition or calculation convention, not a return promise. Cite author, title, year and access date in full, and do not treat an example number as a market quote.

## Boundary case: A one-point change in the discount rate changes value and ranking

Two cash flows: 100 yuan in year one and 100 yuan in year two. At r = 8%, PV = 100 ÷ 1.08 + 100 ÷ 1.08² = 92.59 + 85.73 = 178.32 yuan. At r = 5%, PV = 95.24 + 90.70 = 185.94 yuan. If the second 100 is delayed to year three, at 8% its PV falls to 79.38 and the total to 171.97; moving one cash flow by one year destroys 6.35 yuan of value.

The conclusion reverses when cash flows themselves move with the discount rate: if higher rates come with higher inflation and nominal cash flows rise, real PV need not fall; if cash flows are floating, a fixed r cannot be applied mechanically. The boundary is that PV is a joint assumption about timing, discount rate and cash flow. Using one discount rate for projects of different maturities hides duration and reinvestment risk.

All numbers are teaching assumptions, not project cash flows.

## Related

- Prerequisites: the time value of money (FIN-009), simple and compound interest (FIN-010).
- Applications: bond rights and cash flows (MKT-004), return, risk and cost trade-offs (INV-002), macro scenario analysis (INV-006).
- Uses: deposits, loans, project appraisal and pensions.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Present Value and Discounted Cash Flows: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Present Value and Discounted Cash Flows — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Present Value and Discounted Cash Flows: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Present value</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">converts future…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Present value</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">converts future</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cash flows to</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">today at a</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">discount rate…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Present value…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Present value</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">(PV) is the</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">value today of</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a future cash…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">All figures are</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">hypothetical…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">All figures are</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">hypothetical</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">teaching amounts</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">; state the</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">currency when…</text>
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
  <figcaption>Figure 3: Present Value and Discounted Cash Flows — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Present Value and Discounted Cash Flows: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Present Value and Discounted Cash Flows: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Cash flows and rate must</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">match.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Present value (PV) is the</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">value today of a future</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cash flow at an appropriate</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">discount rate.…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Present Value and Discounted Cash Flows — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Present Value and Discounted Cash Flows: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Present Value and Discounted Cash Flows: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Present value</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">converts future cash…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Cash flows and rate</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">must match.…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Present value (PV) is the value</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">today of a future cash flow at…</text>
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
  <figcaption>Figure 5: Present Value and Discounted Cash Flows — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Concept.** All else equal, a higher discount rate makes present value: A. rise; B. fall; C. unchanged; D. indeterminate.
2. **Calculation.** What is the PV of 200 in year 1 and 300 in year 2 at 5%?
3. **Conditions.** A three-year annuity pays 100 at the beginning of each year at 5%. Is its present value higher or lower than an ordinary annuity, and why?
4. In 100 words, state the core metric in "Present Value and Discounted Cash Flows", including its denominator and unit.
5. Write "present value" and "discounting" as observable variables and name the time gap between them.
6. Find one rule change in "discounted cash flows" and explain how it changes sample coverage.
7. In "Present Value and Discounted Cash Flows": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Present Value and Discounted Cash Flows": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Present Value and Discounted Cash Flows": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "present value".
11. **Misreading repair.** Choose one common misreading about "present value" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
12. **Source check (advanced).** In "Present Value and Discounted Cash Flows", which claim does registered core source [1] ("Principles of Finance 2e, 7.3 Methods for Solving Time Value of Money Problems") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Prerequisites: the time value of money (FIN-009), simple and compound interest (FIN-010). Using the core concepts of "Present Value and Discounted Cash Flows", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** B. A higher rate raises the denominator and lowers PV.

**2.** `200/1.05 + 300/1.05² = 190.48 + 272.11 = 462.59`.

**3.** Higher: the annuity due equals the ordinary annuity times `(1 + 0.05)`, so `272.32 × 1.05 ≈ 285.94`, because each flow arrives one period earlier.

**12.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 7.3 Methods for Solving Time Value of Money Problems" (https://openstax.org/books/principles-finance-2e/pages/7-3-methods-for-solving-time-value-of-money-problems, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Prerequisites: the time value of money (FIN-009), simple and compound interest (FIN-010). In light of the article's core idea: Present value (PV) is the value today of a future cash flow at an appropriate discount rate.  Also state the boundary or counterexample: Present value (PV) is the value today of a future cash flow at an appropriate discount rate.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-011-01"></div>

<div data-photo="PH-FIN-011-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Present value is the reverse of future value; at 5%, 127.63 in five years has a present value of 100, and present value is below future value unless the rate is negative. |
| [2] OpenStax | The present value of an ordinary annuity can be computed in one step as PV = C × [1 − (1 + r)^(−n)] / r; an annuity due requires an additional (1 + r). |
| [3] OpenStax | Unequal multi-period cash flows cannot use the annuity shortcut directly; each flow is discounted and summed, as in the text's five unequal withdrawals discounted at 6%. |
| [4] BIS | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Net bilateral aid flows from DAC donors, Australia (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Net bilateral aid flows from DAC donors, Austria (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Net bilateral aid flows from DAC donors, Belgium (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Net bilateral aid flows from DAC donors, Canada (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Net bilateral aid flows from DAC donors, Poland (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “7.3 Methods for Solving Time Value of Money Problems.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/7-3-methods-for-solving-time-value-of-money-problems> (accessed 2026-10-30)
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “8.2 Annuities.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/8-2-annuities> (accessed 2026-10-30)
3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “9.2 Unequal Payments Using a Financial Calculator or Microsoft Excel.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/9-2-unequal-payments-using-a-financial-calculator-or-microsoft-excel> (accessed 2026-10-30)
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-11-25)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Net bilateral aid flows from DAC donors, Australia (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.AUSL.CD> (accessed 2026-12-19)
8. World Bank. *Net bilateral aid flows from DAC donors, Austria (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.AUTL.CD> (accessed 2026-12-19)
9. World Bank. *Net bilateral aid flows from DAC donors, Belgium (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.BELL.CD> (accessed 2026-12-19)
10. World Bank. *Net bilateral aid flows from DAC donors, Canada (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.CANL.CD> (accessed 2026-12-19)
11. World Bank. *Net bilateral aid flows from DAC donors, Poland (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.POLL.CD> (accessed 2026-12-19)
