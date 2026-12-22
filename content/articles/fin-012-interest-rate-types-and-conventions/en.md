---
lang: en
title: Interest-Rate Types and Conventions
slug: interest-rate-types-and-conventions
summary: A quoted rate means little without its compounding, annualization and risk conventions; compare rates only on a consistent basis.
---


## Definition

An interest rate is the price of borrowing money. A rate convention is the set of rules that turns a quote into comparable cash flows: nominal or real, simple or compound, annualization method, compounding frequency, horizon, benchmark, fixed or floating, and pre- or post-tax.

## Intuition

Two products both quote 5% a year. One pays interest annually; the other compounds monthly. The second earns interest on interest, so its effective annual rate is above 5%. If inflation is 2%, a 5% nominal rate raises purchasing power by only about 3%. Without conventions, quotes cannot be ranked.

## Formal expression

The nominal rate is the quoted rate. The real rate subtracts inflation `π`; the textbook states it as “real interest rate = nominal interest rate − inflation rate”[1]:

<div class="formula" role="math" aria-label="Real rate approximately equals nominal rate minus inflation">r_real ≈ r_nom - π</div>

The exact relationship is `(1 + r_nom) = (1 + r_real)(1 + π)`, which rearranges to `r_real = (r_nom - π) / (1 + π)`. What the approximation drops is the cross term `r_real × π`, so it is close to the exact value only when inflation is low. In the 5% and 2% example the cross term is about 0.06 of a percentage point, exactly the gap between 3.00% and 2.94%.

For a nominal annual rate `r` compounded `m` times a year, the effective annual rate (EAR) is:

<div class="formula" role="math" aria-label="Effective annual rate equals one plus the nominal rate divided by m, raised to m, minus one">EAR = (1 + r/m)^m - 1</div>

The annual percentage rate (APR) is an annualized quote that may ignore intra-year compounding; EAR does not[2]. Under U.S. disclosure rules APR is "a measure of the cost of credit, expressed as a yearly rate"[4]. For a mortgage loan secured by real property or a dwelling, the disclosed APR is also treated as accurate when it results from the disclosed finance charge and that finance charge is itself treated as accurate under §1026.18(d)(1) or §1026.38(o)(2) (or the rescission provisions), in addition to the general tolerances[4]. The finance charge is the dollar cost of consumer credit and, apart from the exclusion in §1026.4(a) for charges of a type payable in a comparable cash transaction and the exclusions in §1026.4(c)–(e), includes charges imposed directly or indirectly by the creditor as an incident to or a condition of the credit[5] — that is the jurisdiction-specific sense in which an APR can carry fees a quoted rate does not. Other jurisdictions define the disclosure differently and this article does not extend the claim. The simple and compound future-value formulas belong to the main article on simple and compound interest (FIN-010); this article keeps only the convention: the rate and the number of periods must be in the same time unit. In `FV = P × (1 + r × t)`, `t` is in years and `r` is an annual rate; in `FV = P × (1 + r)^n`, `r` is the rate per period and `n` the number of periods, and `n` equals the number of years only with annual compounding.

## Conditions and limits

- Match rate frequency to cash-flow frequency: annual rates for annual flows, monthly rates for monthly flows.
- Do not mix nominal and real; match the inflation measure, horizon and currency.
- Distinguish pre-tax and after-tax rates: the textbook lists the taxability of bond interest among the factors behind quoted yields[8]. Reducing a quote by (1 − tax rate) is this article’s own arithmetic convention; the page does not give that formula.
- Quotes may include compensation for credit, term, liquidity and call features[8]; compare against a benchmark with the same risk and maturity (the textbook names the option component as call risk, not as "embedded option").
- Day-count, discount basis and annualization differ by market; 360-day vs 365-day years and discount-basis vs coupon-basis quotes are not directly comparable, and the official rate release uses footnotes to separate these conventions[3].
- The term structure is the pattern of expected yields across maturity periods[6]; the official release publishes constant-maturity yields read off the yield curve at fixed maturities, so a 10-year figure exists even when no security has exactly ten years left[3]. Confirm both quotes use the same maturity convention before comparing them.
- Fixed and floating rates differ because a floating-rate note carries a variable rate tied to a benchmark[7]; this article asks you to check benchmark, reset frequency and caps together — reset frequency and caps are this article’s own checklist, and the cited passage never uses the words cap or floor.

## Worked example

All numbers are hypothetical teaching assumptions; the amounts assume one unnamed currency, so state the currency when applying this to real figures and keep a single unit within an example. Rates are quoted as percentages per year.

**Effective rate.** A 12% nominal annual rate compounded monthly gives `EAR = (1 + 0.12/12)^12 - 1 = 12.6825%`, about 12.68%, above 12%. With annual compounding, EAR is 12%.

**Real rate.** A 5% nominal rate with 2% inflation gives an approximate real rate of `5%-2% = 3.00%`; the exact value is `(1.05/1.02) - 1 = (0.05-0.02)/1.02 = 2.94%`. The gap is the cross term the approximation ignores.

**Frequency.** Principal of 1,000 at a 12% nominal annual rate over one year grows to 1,120 with annual interest (simple interest and annual compounding coincide within one year) and to `1,000 × (1 + 0.12/12)^12 = 1,126.83` with monthly compounding, 6.83 more. The difference comes from the annualization convention alone; the contrast between simple and compound mechanics is the subject of the main article on simple and compound interest (FIN-010).

## Figure

Table 1: EAR for a 12% nominal rate by compounding frequency (percentage per year, hypothetical, not an actual quote)

| Compoundings per year | Effective annual rate |
| ---: | ---: |
| 1 | 12.0000% |
| 2 | 12.3600% |
| 4 | 12.5509% |
| 12 | 12.6825% |
| 365 | 12.7475% |

More frequent compounding raises the effective annual rate.

<figure>
  <svg role="img" aria-labelledby="fig-ear-title fig-ear-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-ear-title">Effective annual rate under different compounding frequencies</title>
    <desc id="fig-ear-desc">Five bars on a zero baseline for one, two, four, twelve and three hundred sixty-five compounding periods a year, giving effective annual rates of 12.0000, 12.3600, 12.5509, 12.6825 and 12.7475 percent. The tallest and shortest bars differ by less than nine pixels.</desc>
    <line x1="60" y1="180" x2="402" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="70" y="41.5" width="52" height="138.5" fill="var(--accent)" opacity="0.55"></rect>
    <rect x="140" y="37.4" width="52" height="142.6" fill="var(--accent)" opacity="0.65"></rect>
    <rect x="210" y="35.2" width="52" height="144.8" fill="var(--accent)" opacity="0.75"></rect>
    <rect x="280" y="33.6" width="52" height="146.4" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="350" y="32.9" width="52" height="147.1" fill="var(--gold)" opacity="0.9"></rect>
    <g fill="var(--muted)" font-size="10" font-family="inherit">
      <text x="60" y="20">Effective annual rate (%, zero baseline, 11.538 px per point)</text>
      <text x="74" y="37">12.0000</text>
      <text x="144" y="33">12.3600</text>
      <text x="214" y="31">12.5509</text>
      <text x="284" y="29">12.6825</text>
      <text x="352" y="28">12.7475</text>
      <text x="80" y="198">1×</text>
      <text x="150" y="198">2×</text>
      <text x="220" y="198">4×</text>
      <text x="286" y="198">12×</text>
      <text x="352" y="198">365×</text>
    </g>
  </svg>
  <figcaption>Figure 1: a 12% nominal annual rate compounding 1, 2, 4, 12 and 365 times a year gives effective annual rates of 12.0000%, 12.3600%, 12.5509%, 12.6825% and 12.7475%. The horizontal axis is categorical, so the spacing does not represent the number of periods, and the vertical axis starts at zero, which is why the five bars differ by under ten pixels: the gain from more frequent compounding diminishes, and 12 to 365 periods adds only 0.065 percentage point.</figcaption>
</figure>

## Diagram: one 5%, two readings

<figure id="figure-rate-readings">
  <svg role="img" aria-labelledby="fig-rate-readings-title-en fig-rate-readings-desc-en" viewBox="0 0 380 300" width="100%">
    <title id="fig-rate-readings-title-en">One 5%, an approximate and an exact real rate</title>
    <desc id="fig-rate-readings-desc-en">The left card subtracts 2.00 from 5.00 and gets 3.00; the right card divides 1.05 by 1.02 and subtracts one, getting 2.94. A note below marks the 0.06-point gap as the cross term the approximation omits.</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">One 5%, two real rates</text>
    <text x="20" y="42" font-size="9.5" fill="var(--muted)" font-family="inherit">Nominal 5.00% | inflation 2.00% | same example, same data</text>
    <rect x="20" y="64" width="160" height="94" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="34" y="84" font-size="9.5" font-weight="600" fill="var(--muted)" font-family="inherit">Approximation</text>
    <text x="34" y="118" font-size="24" font-weight="650" fill="var(--gold)" font-family="inherit">3.00%</text>
    <text x="34" y="142" font-size="9.5" fill="var(--secondary)" font-family="inherit">5.00 − 2.00 = 3.00</text>
    <rect x="200" y="64" width="160" height="94" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="214" y="84" font-size="9.5" font-weight="600" fill="var(--muted)" font-family="inherit">Exact</text>
    <text x="214" y="118" font-size="24" font-weight="650" fill="var(--accent)" font-family="inherit">2.94%</text>
    <text x="214" y="142" font-size="9.5" fill="var(--secondary)" font-family="inherit">(1.05 ÷ 1.02) − 1</text>
    <rect x="20" y="176" width="340" height="62" rx="8" fill="var(--accent-soft)" stroke="var(--border)"/>
    <text x="34" y="198" font-size="11" font-weight="650" fill="var(--accent)" font-family="inherit">Difference: 0.06 percentage points</text>
    <text x="34" y="216" font-size="9.5" fill="var(--secondary)" font-family="inherit">The approximation drops the cross term r_real × π.</text>
    <text x="34" y="232" font-size="9.5" fill="var(--secondary)" font-family="inherit">The gap grows with inflation.</text>
    <text x="190" y="262" font-size="10" fill="var(--muted)" text-anchor="middle" font-family="inherit">5.00% − 2.00% = 3.00%　vs　(1.05 ÷ 1.02) − 1 = 2.94%</text>
    <text x="190" y="282" font-size="9.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Both rates are annual; the 2.00% inflation rate is a teaching assumption.</text>
  </svg>
  <figcaption>Figure 2: with a 5.00% nominal rate and 2.00% inflation, simple subtraction gives 3.00%, while (1.05 ÷ 1.02) − 1 gives 2.94%. The 0.06-point gap is the cross term the approximation omits; the numbers come from the same worked example, not a quote.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Common misconceptions

- **APR equals EAR.** No. APR is an annualized quote; for the same quoted rate without fees, intra-year compounding makes EAR higher, and they coincide only with annual compounding and no fees; when APR includes fees, the two are not the same measure to begin with.
- **A higher nominal rate means a higher real return.** Not necessarily; inflation, taxes and fees matter.
- **Coupon rate equals yield to maturity.** No. Coupon is based on face value; yield uses market price and all cash flows. The definitions and their assumptions are in the main article on bond rights and cash flows (MKT-004); this article keeps only the conclusion that the two bases differ.
- **All 5% rates are comparable.** No. Horizon, risk, liquidity, quoting basis and tax treatment must match.

<!-- kp-supplement:start -->
## Knowledge-point review

### nominal and real rates

**Definition**: The nominal rate is the contractual money rate; the real rate is the purchasing-power rate after inflation.

**Mechanism**: The Fisher equation approximates nominal as real plus expected inflation; taxing nominal interest lowers after-tax real returns.

**Example**: For example, a 5 percent nominal rate with 3 percent inflation leaves about 2 percent real; a 20 percent interest tax cuts the after-tax real return further.

**Boundary**: The split does not settle risk premia; expected inflation, tax rules and compounding break the approximation, and real rates can be negative.

### term

**Definition**: Term is the length of funding or contract maturity; short, medium and long rates carry different refinancing and price risk.

**Mechanism**: A yield curve links rates across maturities, and its upward, inverted or flat shape reflects growth, inflation and policy expectations.

**Example**: For example, a 10-year government yield is usually above a 1-year yield because locking in longer carries more inflation and rate uncertainty.

**Boundary**: Term is not the only risk dimension; credit, liquidity and embedded options matter, and curve shape reflects supply and hedging demand, not a pure forecast.

### benchmark rate

**Definition**: A benchmark rate is a risk-free or near-risk-free reference for pricing other rates, such as government yields, policy rates and interbank rates.

**Mechanism**: It transmits through maturity, credit and liquidity to loans, bonds and derivatives; reforms replaced LIBOR with compounded overnight rates.

**Example**: For example, a floating loan priced at benchmark plus 100 basis points becomes more expensive when the benchmark rises.

**Boundary**: A benchmark is not absolutely risk-free; bases differ in maturity and collateral, and manipulation, liquidity droughts and transitions affect pricing.

### credit and liquidity premia

**Definition**: A credit premium compensates uncertainty over default losses, while a liquidity premium compensates slow or costly trading.

**Mechanism**: Both vary with the cycle, collateral, issue size and risk appetite; lower-rated, longer and off-exchange assets usually carry more.

**Example**: For example, a same-maturity corporate bond may yield 200 basis points over government debt, compensating both default and illiquidity.

**Boundary**: Premia are not risk-free income; credit spreads can underprice tail losses, liquidity premia spike under stress, and valuation and passive flows distort them.

### interest-rate conventions

**Definition**: Rate conventions specify the day count, compounding frequency, basis and fee treatment, so one nominal rate can imply different costs.

**Mechanism**: APR, effective annual rate and continuous compounding differ; day-count, leap years and prepayment change interest.

**Example**: For example, a card's 1 percent monthly charge on outstanding balances can annualise well above 12 percent.

**Boundary**: Conventions are not details; fees, compounding and repayment Timing materially change cost, cross-market comparison needs standardisation, and disclosure cannot remove all confusion.
### Data and institutional check: interest-rate types

Before using "interest-rate types" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns nominal and real interest rates.

Third, the institutional boundary. effective annual rate is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: interest-rate types

Learning "interest-rate types" should not stop at a definition. The real exercise is to separate it from "nominal and real interest rates": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "effective annual rate" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of interest-rate types still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind nominal and real interest rates reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "interest-rate types" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "nominal and real interest rates" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: nominal and real rates, term, benchmark rate

| Check | Question | Failure signal |
| --- | --- | --- |
| nominal and real rates | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| term | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| benchmark rate | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (FIN-M07)

This module registers 5 knowledge points: nominal and real rates; term; benchmark rate; credit and liquidity premia; interest-rate conventions. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- nominal and real rates (linked articles: FIN-012, FIN-034, FIN-043): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- term (linked articles: FIN-012, FIN-034, FIN-043): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- benchmark rate (linked articles: FIN-012, FIN-034, FIN-043): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- credit and liquidity premia (linked articles: FIN-012, FIN-034, FIN-043): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- interest-rate conventions (linked articles: FIN-012, FIN-034, FIN-043): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Prerequisite: The Time Value of Money (FIN-009).
- Applications: Simple and Compound Interest (FIN-010), Present Value and Discounted Cash Flows (FIN-011), Risk Premium (FIN-013), Bond Rights and Cash Flows (MKT-004).
- Contexts: deposits, loans, bond quotes and project discount rates.
- Background entry points: [9][10]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Interest-Rate Types and Conventions: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Interest-Rate Types and Conventions — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Interest-Rate Types and Conventions: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A quoted rate</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">means little…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A quoted rate</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">means little</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">without its</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">compounding,</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">annualization…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: An</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">interest rate is…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: An</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">interest rate</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is the price of</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">borrowing money.</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">All numbers are</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">hypothetical…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">All numbers are</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">hypothetical</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">teaching assumpt</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ions; the</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">amounts assume…</text>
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
  <figcaption>Figure 3: Interest-Rate Types and Conventions — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Interest-Rate Types and Conventions: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Interest-Rate Types and Conventions: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Match rate frequency to</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cash-flow frequency: annual</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rates for annual flows,</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">monthly rates for monthly…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An interest rate is the</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">price of borrowing money.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Interest-Rate Types and Conventions — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Interest-Rate Types and Conventions: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Interest-Rate Types and Conventions: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A quoted rate means</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">little without its…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Match rate frequency</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">to cash-flow…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An interest rate is the price</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">of borrowing money.…</text>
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
  <figcaption>Figure 5: Interest-Rate Types and Conventions — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-012-deposit-rate-6-en-t wbf-fin-012-deposit-rate-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-012-deposit-rate-6-en-t">Deposit interest rate: five countries (1990–2024)</title>
<desc id="wbf-fin-012-deposit-rate-6-en-d">World Bank annual deposit interest rate series; complete annual observations for five countries from 1990 to 2024 (35 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,56.7 53.2,199.9 64.4,189.0 75.5,159.7 86.7,127.9 97.9,214.4 109.1,214.9 120.2,214.9 131.4,214.8 142.6,214.9 153.8,215.0 164.9,215.0 176.1,215.0 187.3,214.9 198.5,215.1 209.6,215.0 220.8,215.1 232.0,215.1 243.2,215.1 254.4,215.2 265.5,215.2 276.7,215.1 287.9,215.2 299.1,215.2 310.2,215.2 321.4,215.1 332.6,215.1 343.8,215.2 354.9,215.2 366.1,215.2 377.3,215.3 388.5,215.2 399.6,215.1 410.8,215.1 422.0,215.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,214.6 53.2,214.9 64.4,215.0 75.5,215.0 86.7,215.1 97.9,215.1 109.1,215.1 120.2,215.1 131.4,215.1 142.6,215.2 153.8,215.2 164.9,215.2 176.1,215.3 187.3,215.3 198.5,215.3 209.6,215.3 220.8,215.2 232.0,215.2 243.2,215.2 254.4,215.3 265.5,215.3 276.7,215.2 287.9,215.2 299.1,215.2 310.2,215.3 321.4,215.3 332.6,215.3 343.8,215.3 354.9,215.3 366.1,215.3 377.3,215.3 388.5,215.3 399.6,215.2 410.8,215.1 422.0,215.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,215.2 53.2,215.2 64.4,215.2 75.5,215.1 86.7,215.1 97.9,215.1 109.1,215.2 120.2,215.2 131.4,215.3 142.6,215.3 153.8,215.3 164.9,215.3 176.1,215.3 187.3,215.3 198.5,215.3 209.6,215.3 220.8,215.3 232.0,215.3 243.2,215.3 254.4,215.3 265.5,215.3 276.7,215.3 287.9,215.3 299.1,215.3 310.2,215.3 321.4,215.3 332.6,215.3 343.8,215.3 354.9,215.3 366.1,215.3 377.3,215.3 388.5,215.3 399.6,215.3 410.8,215.3 422.0,215.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,215.0 53.2,214.9 64.4,215.0 75.5,215.1 86.7,215.1 97.9,215.0 109.1,215.0 120.2,215.0 131.4,214.7 142.6,214.9 153.8,215.1 164.9,215.1 176.1,215.1 187.3,215.1 198.5,215.2 209.6,215.2 220.8,215.1 232.0,215.2 243.2,215.2 254.4,215.2 265.5,215.2 276.7,215.2 287.9,215.2 299.1,215.2 310.2,215.2 321.4,215.2 332.6,215.2 343.8,215.2 354.9,215.2 366.1,215.2 377.3,215.2 388.5,215.3 399.6,215.3 410.8,215.2 422.0,215.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,214.8 53.2,215.0 64.4,215.1 75.5,215.0 86.7,215.1 97.9,214.6 109.1,214.9 120.2,215.0 131.4,215.1 142.6,215.1 153.8,215.2 164.9,215.2 176.1,215.3 187.3,215.3 198.5,215.3 209.6,215.3 220.8,215.3 232.0,215.3 243.2,215.3 254.4,215.3 265.5,215.3 276.7,215.3 287.9,215.3 299.1,215.3 310.2,215.3 321.4,215.3 332.6,215.3 343.8,215.3 354.9,215.3 366.1,215.3 377.3,215.3 388.5,215.3 399.6,215.3 410.8,215.2 422.0,215.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">10146 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-750.9 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">Brazil</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">Chile</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">China</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Indonesia</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Mexico</text>
</svg>
  <figcaption>Figure 6: Deposit interest rate: five countries (1990–2024). Unit: %; sample: 5 countries, complete annual series from 1990 to 2024, 35 annual observations (Brazil, Chile, China, Indonesia, Mexico); Source: World Bank Open Data (FR.INR.DPST), see source [17]; reproducible data table: docs/data-verification/wb-fin-012-deposit-rate.csv.</figcaption>
</figure>

## Exercises

1. **Concept.** A 6% nominal annual rate compounded monthly has an EAR above, equal to or below 6%?
2. **Calculation.** What is the EAR of an 8% nominal annual rate compounded quarterly?
3. **Conditions.** A loan advertises “5% a year” but compounds monthly and charges fees. What else is needed to compare it with a 5% annual-compounding loan?
4. **Source check (advanced).** In "Interest-Rate Types and Conventions", which claim does registered core source [1] ("Principles of Finance 2e, 3.4 Interest Rates") support? State the claim and give two checks for the source's currency and definition.
5. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: The Time Value of Money (FIN-009). Using the core concepts of "Interest-Rate Types and Conventions", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
6. **Key-point check.** In "Interest-Rate Types and Conventions", what is the definition of the knowledge point "nominal and real rates", and what mechanism does it describe?
7. **Boundary check.** How does "Interest-Rate Types and Conventions" describe the boundary of the knowledge point "nominal and real rates"? Give one example or counterexample from the article.
8. **Key-point check.** In "Interest-Rate Types and Conventions", what is the definition of the knowledge point "term", and what mechanism does it describe?
9. **Boundary check.** How does "Interest-Rate Types and Conventions" describe the boundary of the knowledge point "term"? Give one example or counterexample from the article.
10. **Key-point check.** In "Interest-Rate Types and Conventions", what is the definition of the knowledge point "benchmark rate", and what mechanism does it describe?
11. **Boundary check.** How does "Interest-Rate Types and Conventions" describe the boundary of the knowledge point "benchmark rate"? Give one example or counterexample from the article.

<details>
<summary>Suggested answers</summary>

**1.** Above 6%. Monthly compounding earns interest on interest: `EAR = (1 + 0.06/12)^12 - 1 ≈ 6.17%`.

**2.** `(1 + 0.08/4)^4 - 1 = 8.2432%`, about 8.24%.

**3.** Fees, actual day-count, repayment schedule, prepayment terms and after-tax cost; compare an all-in annualized cost, not the quoted rate alone.

**4.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 3.4 Interest Rates" (https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**5.** Reference answer: Prerequisite: The Time Value of Money (FIN-009). In light of the article's core idea: An interest rate is the price of borrowing money.  Also state the boundary or counterexample: Example: For example, a 5 percent nominal rate with 3 percent inflation leaves about 2 percent real; a 20 percent interest tax cuts the after-tax real return further. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**6.** Reference answer — Definition: The nominal rate is the contractual money rate; the real rate is the purchasing-power rate after inflation. Mechanism: The Fisher equation approximates nominal as real plus expected inflation; taxing nominal interest lowers after-tax real returns.

**7.** Reference answer — Boundary: The split does not settle risk premia; expected inflation, tax rules and compounding break the approximation, and real rates can be negative. Example: For example, a 5 percent nominal rate with 3 percent inflation leaves about 2 percent real; a 20 percent interest tax cuts the after-tax real return further.

**8.** Reference answer — Definition: Term is the length of funding or contract maturity; short, medium and long rates carry different refinancing and price risk. Mechanism: A yield curve links rates across maturities, and its upward, inverted or flat shape reflects growth, inflation and policy expectations.

**9.** Reference answer — Boundary: Term is not the only risk dimension; credit, liquidity and embedded options matter, and curve shape reflects supply and hedging demand, not a pure forecast. Example: For example, a 10-year government yield is usually above a 1-year yield because locking in longer carries more inflation and rate uncertainty.

**10.** Reference answer — Definition: A benchmark rate is a risk-free or near-risk-free reference for pricing other rates, such as government yields, policy rates and interbank rates. Mechanism: It transmits through maturity, credit and liquidity to loans, bonds and derivatives; reforms replaced LIBOR with compounded overnight rates.

**11.** Reference answer — Boundary: A benchmark is not absolutely risk-free; bases differ in maturity and collateral, and manipulation, liquidity droughts and transitions affect pricing. Example: For example, a floating loan priced at benchmark plus 100 basis points becomes more expensive when the benchmark rises.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-012-01"></div>

<div data-photo="PH-FIN-012-02"></div>

<div data-photo="PH-FIN-012-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | The nominal rate is the quoted rate; the real rate equals the nominal rate minus inflation and is the true cost of borrowing and reward for lending; lenders charge a risk premium for higher risk. |
| [2] OpenStax | Stated (nominal) and effective rates differ; a 1.5% monthly rate compounds to (1+0.015)^12−1 = 19.56% a year, not the 18% obtained by multiplying by 12. |
| [3] Board of Governors of the Federal Reserve System | Footnotes 3 and 4 state verbatim "Annualized using a 360-day year or bank interest." and "On a discount basis."; Treasury constant-maturity yields are adjusted/interpolated from the daily yield curve, so a rate number must be read with its accrual and annualization convention. The same page's methodology states verbatim: "The constant maturity yield values are read from the yield curve at fixed maturities, currently 1, 3, and 6 months and 1, 2, 3, 5, 7, 10, 20, and 30 years. This method provides a yield for a 10-year maturity, for example, even if no outstanding security has exactly 10 years remaining to maturity" |
| [4] eCFR (Electronic Code of Federal Regulations) | The regulated definition reads verbatim "The annual percentage rate is a measure of the cost of credit, expressed as a yearly rate, that relates the amount and timing of value received by the consumer to the amount and timing of payments made.". For a mortgage loan secured by real property or a dwelling, paragraph (a)(4) adds, in addition to the general tolerances in (a)(2)/(a)(3), that the disclosed annual percentage rate "shall also be considered accurate if: ( i ) The rate results from the disclosed finance charge;" and the disclosed finance charge is treated as accurate under §1026.18(d)(1) or §1026.38(o)(2) (or the rescission provisions); the rule does not apply to every credit. The section itself does not enumerate fees; §1026.4 does. |
| [5] eCFR (Electronic Code of Federal Regulations) | The scope reads verbatim "The finance charge is the cost of consumer credit as a dollar amount. It includes any charge payable directly or indirectly by the consumer and imposed directly or indirectly by the creditor as an incident to or a condition of the extension of credit. It does not include any charge of a type payable in a comparable cash transaction.", so, apart from the paragraph (a) exclusion for charges of a type payable in a comparable cash transaction and the exclusions in paragraphs (c)–(e), a charge imposed as an incident to or a condition of the credit is part of the finance charge. |
| [6] OpenStax | The definition of the term structure reads verbatim "The expected yields of various bonds across different maturity periods are referred to as the term structure of interest rates." |
| [7] OpenStax | Fixed versus floating reads verbatim "A floating-rate note is a form of debt instrument that is similar to a standard fixed-rate bond but has a variable interest rate", with benchmarks "Rates for floating-rate bonds are typically tied to a benchmark interest rate that exists in the economy. Common benchmark rates include the US Treasury note rate, the Federal Reserve funds rate (federal funds rate), the London Interbank Offered Rate (LIBOR), and the prime rate". The passage never uses the words cap or floor, so interest-rate caps and floors are not this source's point. |
| [8] OpenStax | Compensation components in quoted yields read verbatim "Prevailing interest rates are among the most critical of these, but also important are factors such as maturity periods, the taxability of bond interest, the credit standing of bond issuers, and the likelihood of bond call, or issuers paying off their debt early"; the option component appears as call risk: "Call risk is the risk of bonds being redeemed or called by the issuing firm before their maturity dates"; liquidity risk: "If investors believe that a bond may be difficult to sell, it will likely have a higher yield." |
| [9] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [10] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [11] World Bank | The World Bank World Development Indicators series “Interest payments (% of expense)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Access to electricity (% of urban population)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | The World Bank Open Data indicator “110000:INDIVIDUAL CONSUMPTION EXPENDITURE BY HOUSEHOLDS” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [14] World Bank | The World Bank Open Data indicator “110100:FOOD AND NON-ALCOHOLIC BEVERAGES” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [15] World Bank | The World Bank Open Data indicator “1101000:FOOD AND NON-ALCOHOLIC BEVERAGES” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [16] World Bank | The World Bank Open Data indicator “Self-Employed-Bottom 40 Percent (%), Female” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [17] World Bank | Used to show long-run levels and volatility of deposit rates; the series is a posted bank rate shaped by maturity, minimum balances and financial repression, not the after-tax return actually received by savers. |

## Sources

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “3.4 Interest Rates.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates> (accessed 2026-10-30)
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “8.4 Stated versus Effective Rates.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/8-4-stated-versus-effective-rates> (accessed 2026-10-30)
3. Board of Governors of the Federal Reserve System. “H.15 Selected Interest Rates.” U.S. Government work, 17 U.S.C. §105 (evidenced 2026-11-02; embedded third-party charts and logos are excluded). <https://www.federalreserve.gov/releases/h15/default.htm> (accessed 2026-10-30)

4. Consumer Financial Protection Bureau. “12 CFR §1026.22 Determination of annual percentage rate.” eCFR. U.S. Government work, 17 U.S.C. §105; eCFR states it is not an official legal edition. <https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-A/section-1026.22> (accessed 2026-11-03)

5. Consumer Financial Protection Bureau. “12 CFR §1026.4 Finance charge.” eCFR. U.S. Government work, 17 U.S.C. §105; eCFR states it is not an official legal edition. <https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-A/section-1026.4> (accessed 2026-11-03)

6. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “10.3 Using the Yield Curve.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/10-3-using-the-yield-curve> (accessed 2026-11-03)

7. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “10.1 Characteristics of Bonds.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/10-1-characteristics-of-bonds> (accessed 2026-11-03)

8. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “10.4 Risks of Interest Rates and Default.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/10-4-risks-of-interest-rates-and-default> (accessed 2026-11-03)
9. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
10. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
11. World Bank. *Interest payments (% of expense) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.XPN.INTP.ZS> (accessed 2026-12-19)
12. World Bank. *Access to electricity (% of urban population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.3_ACCESS.ELECTRICITY.URBAN> (accessed 2026-12-19)
13. World Bank. *110000:INDIVIDUAL CONSUMPTION EXPENDITURE BY HOUSEHOLDS — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110000> (accessed 2026-12-19)
14. World Bank. *110100:FOOD AND NON-ALCOHOLIC BEVERAGES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110100> (accessed 2026-12-19)
15. World Bank. *1101000:FOOD AND NON-ALCOHOLIC BEVERAGES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101000> (accessed 2026-12-19)
16. World Bank. *Self-Employed-Bottom 40 Percent (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.SelfEmp.B40> (accessed 2026-12-19)
17. World Bank. *World Bank Open Data indicator FR.INR.DPST: Deposit interest rate (%)*. World Bank. <https://data.worldbank.org/indicator/FR.INR.DPST> (accessed 2026-12-21)
