---
lang: en
title: Simple and Compound Interest
slug: simple-and-compound-interest
summary: >-
  Simple interest is charged only on principal, while compound interest adds
  interest to principal and earns interest on it; the same rate and horizon can
  produce different future values and effective annual rates depending on the
  method and compounding frequency.
---

## Definition

Simple interest is calculated only on the original principal; interest is not added to principal. Compound interest adds each period’s interest to principal, so the next period earns on principal plus accrued interest — “interest on interest.” Simple growth is linear; compound growth accelerates over time.

## Intuition

1,000 (currency units are assumed; state the currency when applying this to real figures) at 5% for three years. Simple interest is 50 each year, ending at 1,150. Under compounding, year 1 earns 50, year 2 earns 52.50 on 1,050, and year 3 earns 55.13 on 1,102.50, ending at 1,157.63. The extra 7.63 comes from interest earning interest.

## Formal expression

Simple interest and future value:

<div class="formula" role="math" aria-label="Simple interest equals present value times rate times time">I = PV × r × t</div>

<div class="formula" role="math" aria-label="Simple future value equals present value times one plus rate times time">FV = PV × (1 + r × t)</div>

Compound future value:

<div class="formula" role="math" aria-label="Compound future value equals present value times one plus rate to the n">FV = PV × (1 + r)^n</div>

With `m` compounding periods per year:

<div class="formula" role="math" aria-label="Future value equals present value times one plus rate divided by m, raised to m times n">FV = PV × (1 + r/m)^(m×n)</div>

Effective annual rate:

<div class="formula" role="math" aria-label="Effective annual rate equals one plus the nominal rate divided by m, raised to m, minus one">EAR = (1 + r/m)^m - 1</div>

Continuous compounding:

<div class="formula" role="math" aria-label="Continuous future value equals present value times e to the rate times time">FV = PV × e^(r×t)</div>

`PV` is the principal (the present value at the start) expressed in currency, `e ≈ 2.71828`, and rates are always written as decimals. What `r`, `t`, `n` and `m` stand for depends on the formula, and the uses must not be mixed:

- `I = PV × r × t` and `FV = PV × (1 + r × t)`: `r` is the nominal annual rate and `t` is years;
- `FV = PV × (1 + r)^n`: `r` is the rate **per period** and `n` is the **number of periods**, and the two must use the same time unit (an annual rate with years, a monthly rate with months);
- `FV = PV × (1 + r/m)^(m×n)` and `EAR = (1 + r/m)^m - 1`: `r` is the nominal annual rate, `m` is compounds per year and `n` is years, so `m×n` is the total number of periods and `r/m` is the rate per period;
- `FV = PV × e^(r×t)`: `r` is the nominal annual rate quoted on a continuous-compounding basis and `t` is years.

All amounts in this article are hypothetical teaching figures; when applying them to real products, state the currency, the rate convention and the compounding frequency.

Compounding, as OpenStax defines it, means later periods earn on interest already earned — interest on interest — with future value FV = PV × (1 + r)^n [1].

## Conditions and limits

1. **Simple interest assumes no reinvestment.** The textbook contrast is verbatim: "Simple interest applies to year 1 while compound interest or “interest on interest” applies to year 2."[1]. Which products actually use simple interest is not asserted here — this site retrieved no per-jurisdiction interest rules, so "short-term money-market instruments, some loans and legal interest" is the article's own illustration. What is checkable is that conventions vary by instrument: the official release footnotes some short-term series "Annualized using a 360-day year or bank interest." and others "On a discount basis."[3].
2. **Compound interest assumes reinvestment at the same rate.** Early withdrawal, floating rates, taxes and fees change the result.
3. **A nominal rate must be read with its frequency.** 12% annual and 12% monthly differ [2]; compare effective annual rates.
4. **Negative rates are possible.** The formulas still work, but future value is below present value.
5. **Inflation, taxes and credit risk are outside the formula.** Nominal amounts are not purchasing power.
6. **Continuous compounding is a mathematical limit.** It is not every product’s convention.

## Worked example

All figures are hypothetical.

**Single sum.** `PV = 1,000`, nominal annual rate `r = 5%`, `t = 3` years:

- Simple: `FV = 1,000 × (1 + 0.05 × 3) = 1,000 × 1.15 = 1,150`.
- Compound: `FV = 1,000 × 1.05³ = 1,157.63` (`1.05³ = 1.157625`).
- Difference: `1,157.63 - 1,150 = 7.63`, which is the interest earned on accrued interest in years two and three (2.50 plus 5.13).

**Frequency.** A nominal annual rate must be read together with its compounding frequency: at 12%, the EAR is exactly 12% when compounded annually and above 12% (about 12.68%) when compounded monthly, since the rate per period is `0.12/12 = 1%`. The period-by-period comparison and full worked figures are in the interest-rate types and conventions article (FIN-012) and are not repeated here. The same “12%” is not the same annual rate.

**Long horizon.** 1,000 at 5% for 30 years: simple `2,500`; compound `4,321.94`. The gap widens with time.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-interest-title-en fig-interest-desc-en" viewBox="0 0 520 220" width="100%">
    <title id="fig-interest-title-en">Simple and compound growth over three years</title>
    <desc id="fig-interest-desc-en">At five percent, one thousand grows by fifty a year under simple interest and reaches one thousand one hundred fifty-seven point six three under compounding after three years.</desc>
    <line x1="70" y1="180" x2="480" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <line x1="70" y1="30" x2="70" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <g fill="var(--muted)" font-size="10" font-family="inherit">
      <text x="60" y="196">0</text>
      <text x="160" y="196">1</text>
      <text x="260" y="196">2</text>
      <text x="360" y="196">3 years</text>
      <text x="25" y="184">1,000</text>
      <text x="25" y="124">1,100</text>
      <text x="25" y="64">1,200</text>
    </g>
    <polyline points="70,180 170,150 270,120 370,90" fill="none" stroke="var(--muted)" stroke-width="2"></polyline>
    <polyline points="70,180 170,150 270,118.5 370,85.4" fill="none" stroke="var(--accent)" stroke-width="2"></polyline>
    <g fill="var(--muted)" font-size="10" font-family="inherit">
      <text x="380" y="104">simple</text>
      <text x="380" y="78" fill="var(--accent)">compound</text>
    </g>
  </svg>
  <figcaption>Figure 1: Growth of 1,000 at 5% under simple and compound interest (teaching assumption, not actual product returns).</figcaption>
</figure>

Table 1: Future values under simple and compound interest (currency, teaching assumption)

| Year end | Simple | Compound |
| ---: | ---: | ---: |
| 0 | 1,000.00 | 1,000.00 |
| 1 | 1,050.00 | 1,050.00 |
| 2 | 1,100.00 | 1,102.50 |
| 3 | 1,150.00 | 1,157.63 |

## Common misconceptions

- **Compounding guarantees high returns.** No: returns can be negative, and fees and taxes erode them.
- **The same nominal rate means the same return.** No: compounding frequency changes the effective rate.
- **Simple interest is always below compound interest.** No: that usually holds for positive rates over more than one period; with less than one period or negative rates, do not apply it mechanically.
- **The annual rate is the true annual cost.** No: a nominal rate must be read with its compounding frequency[2]; taking U.S. disclosure rules as the example, 12 CFR §1026.4 reads verbatim "The finance charge is the cost of consumer credit as a dollar amount. It includes any charge payable directly or indirectly by the consumer and imposed directly or indirectly by the creditor as an incident to or a condition of the extension of credit"[4], so a charge imposed as an incident to or condition of the credit belongs to the finance charge from which the annualized cost is derived — this site did not retrieve the equivalent Chinese or EU disclosure text, so the item illustrates one jurisdiction and does not claim the same treatment everywhere; and short-term rates are quoted on a 360-day or discount basis[3]. Each of the three changes what the same percentage actually costs.

A nominal rate must be read with its compounding frequency: 1.5% a month gives (1+0.015)^12 − 1, an effective annual rate of 19.56% in the OpenStax worked example [2].

## Statement: separate rate, frequency, fees and horizon

Separate four columns: annual rate, compounding frequency, fees and horizon. For 1,000 yuan at 5% over three years, annual compounding gives 1,157.63 yuan and monthly compounding 1,161.47 yuan; frequency adds only 3.84 yuan. At the same 5% over 30 years, monthly compounding gives 4,467.74 yuan, and time turns the 3.84 yuan into 145.80 yuan.

Put fees on the same statement. A 1% annual fee leaves a 4% net rate and 1,124.86 yuan after three years, 32.77 yuan less than without the fee. That 32.77 yuan is already larger than the 3.84 yuan from monthly versus annual compounding. For small short-term accounts, fees matter more than frequency; over long horizons both compound.

Negative rates need their own line. At -5% over three years, simple interest gives 850.00 yuan and compound interest 857.38 yuan. The compound value is higher because each period charges interest on a shrinking base; it is not an improvement in return. When a product advertises 'compounding', ask for the rate sign, fees and horizon first.

Refutation: only compare further if the product beats the alternative by at least 30 basis points on the same horizon, frequency and fee basis. If it changes only frequency and hides fees, the comparison is invalid. The residual risk is early-withdrawal penalties and taxes, which the statement may not show.

Tax changes the ranking. If interest is taxed at 20% each year, a 5% pre-tax rate becomes 4% after tax, and the three-year value is 1,124.86 yuan, close to the 1% fee case. When tax and fees coexist, recompute the net rate year by year as (1+r×(1-t)-f); do not subtract two percentages directly.

Liquidity belongs on the statement too. Early withdrawal from a term deposit may earn the demand-deposit rate, a money-fund redemption has a settlement delay, and a wealth product's 'performance benchmark' is not a guaranteed return. Write horizon, fees, tax and liquidity on four lines before discussing compounding.

## Boundary case: frequency, fees, and negative rates

Start with 1,000 at a 5% annual rate for three years. Annual compounding gives 1,000 × 1.05³ = 1,157.63; monthly compounding at 5%/12 gives 1,000 × (1 + 0.05/12)³⁶ = 1,161.47. The frequency adds only 3.84 because the horizon is short and the rate is low. At 30 years, annual compounding gives 4,321.94 and monthly compounding 4,467.74, a gap of 145.80.

Fees can reverse the advantage. A 1% annual fee leaves a 4% net rate, so the three-year value is 1,124.86, or 32.77 less than the no-fee case. That gap is larger than the 3.84 gained from monthly compounding. For a small short-term account, fees usually matter more than frequency; for a long-term account, both compound.

Fees can reverse the advantage. A 1% annual fee leaves a 4% net rate, so the three-year value is 1,124.86, or 32.77 less than the no-fee case. That gap is larger than the 3.84 gained from monthly compounding. If the fee is instead deducted from the account balance each year, the three-year value is about 1,121.68: lower than 1,124.86 because the fee is charged on the gross balance, not on the net rate. For a small short-term account, fees usually matter more than frequency; for a long-term account, both compound, and the fee basis must be written into the statement.

Negative rates also change the direction. At -5% for three years, simple interest gives 1,000 × (1 - 0.05 × 3) = 850.00, while compound interest gives 1,000 × 0.95³ = 857.38. Compounding is 7.38 higher because each period charges interest on a smaller base. That does not make a negative rate desirable; it shows that compounding follows the sign of the rate.

| Case | Calculation | Terminal value |
| --- | --- | ---: |
| 5%, annual, 3 years | 1,000 × 1.05³ | 1,157.63 |
| 5%, monthly, 3 years | 1,000 × (1 + 0.05/12)³⁶ | 1,161.47 |
| 5%, monthly, 30 years | 1,000 × (1 + 0.05/12)³⁶⁰ | 4,467.74 |
| 5%, 1% annual fee, 3 years | 1,000 × 1.04³ | 1,124.86 |
| -5%, simple, 3 years | 1,000 × (1 - 0.15) | 850.00 |
| -5%, compound, 3 years | 1,000 × 0.95³ | 857.38 |

The boundary is explicit: align horizon, frequency, and fees before comparing products; in the short run fees dominate, in the long run both compound; with negative rates, a higher compound value only reflects a shrinking base. A claim that “compounding makes you earn more” without fees and horizon is not a valid comparison.

## Related

- Prerequisite: the time value of money (FIN-009).
- Continue with: present value and discounted cash flows (FIN-011), interest-rate types and conventions (FIN-012), bond rights and cash flows (MKT-004), real returns and purchasing power (INV-003).
- Applications: deposits, loans, credit cards and cash and money-market instruments (MKT-002).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

Simple interest pays on principal only; compound interest pays on principal and accrued interest. More frequent compounding raises the effective annual rate. A 5% nominal rate compounded monthly gives an EAR near 5.12%; continuous compounding near 5.13%. Compare products by compounding frequency, fee timing and prepayment rules, not the headline annual rate. Time magnifies the difference: over 30 years a 1% fee can consume a large share of terminal value.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Simple and Compound Interest: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Simple and Compound Interest — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Simple and Compound Interest: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Simple interest</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">is charged only…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Simple interest</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is charged only</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">on principal,</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">while compound</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">interest adds…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Simple interest…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Simple interest</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is calculated</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">only on the</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">original princip…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">All figures are</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">hypothetical.…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">All figures are</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">hypothetical.</text>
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
  <figcaption>Figure 2: Simple and Compound Interest — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Simple and Compound Interest: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Simple and Compound Interest: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Simple interest assumes no</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reinvestment.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Simple interest is</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">calculated only on the</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">original principal;</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">interest is not added to…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Simple and Compound Interest — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Simple and Compound Interest: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Simple and Compound Interest: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Simple interest is</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">charged only on…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Simple interest</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">assumes no reinvestme…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Simple interest is calculated</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">only on the original principal…</text>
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
  <figcaption>Figure 4: Simple and Compound Interest — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="p7-fin-010-title p7-fin-010-desc" viewBox="0 0 460 300" width="100%">
    <title id="p7-fin-010-title">Terminal value of 1,000 yuan by frequency and horizon</title>
    <desc id="p7-fin-010-desc">Three-year values at 5% annual, monthly and after a 1% fee, plus 30-year monthly; teaching assumptions.</desc>
    <text x="18" y="26" fill="var(--muted)" font-size="10.5" font-family="inherit">Terminal value, CNY</text>
    <line x1="180.0" y1="44" x2="180.0" y2="258" stroke="var(--border)" stroke-width="1.2"></line>
    <g>
      <text x="18" y="76" fill="var(--text)" font-size="11.5" font-family="inherit">3y annual</text>
      <rect x="180.0" y="60" width="54.4" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="242.4" y="76" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">1,157.63</text>
    </g>
    <g>
      <text x="18" y="130" fill="var(--text)" font-size="11.5" font-family="inherit">3y monthly</text>
      <rect x="180.0" y="114" width="54.6" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="242.6" y="130" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">1,161.47</text>
    </g>
    <g>
      <text x="18" y="184" fill="var(--text)" font-size="11.5" font-family="inherit">1% fee</text>
      <rect x="180.0" y="168" width="52.9" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="240.9" y="184" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">1,124.86</text>
    </g>
    <g>
      <text x="18" y="238" fill="var(--text)" font-size="11.5" font-family="inherit">30y monthly</text>
      <rect x="180.0" y="222" width="210.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="398.0" y="238" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">4,467.74</text>
    </g>
    <text x="180.0" y="278" fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">0</text>
  </svg>
  <figcaption>Figure 5: terminal value of 1,000 yuan by frequency and horizon. 5% annual, monthly, after a 1% fee and 30-year monthly; teaching example.</figcaption>
</figure>



## Exercises

1. **Concept.** Which method charges interest only on the original principal? A. Compound; B. Simple; C. Continuous compounding; D. Effective annual rate.
2. **Calculation.** For 2,000 at 6% over four years, what are the simple and compound future values? What is the difference?
3. **Conditions.** Product A pays a 12% nominal annual rate compounded monthly; product B pays a 12.2% effective annual rate. Which is higher? Why can the two “12%” rates not be compared directly?
4. Explain the causal chain between “simple interest” and “compound interest” with the article's framework, and name one observable indicator.
5. In "Simple and Compound Interest": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Transfer.** Apply the mechanism of "simple interest" from "Simple and Compound Interest" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
7. **Misreading repair.** Choose one common misreading about "simple interest" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
8. **Source check (advanced).** In "Simple and Compound Interest", which claim does registered core source [1] ("Principles of Finance 2e, 7.2 Time Value of Money (TVM) Basics") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: the time value of money (FIN-009). Using the core concepts of "Simple and Compound Interest", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Simple and Compound Interest" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "Simple and Compound Interest": Simple and compound growth over three years. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** B. Basis: Simple interest is calculated only on the original principal; interest is not added to principal. 

**2.** Simple `2,000 × (1 + 0.06 × 4) = 2,480`; compound `2,000 × 1.06⁴ = 2,524.95`; difference `44.95`.

**3.** A is higher: with the formula in this article, `EAR = (1 + r/m)^m - 1` at `r = 0.12` and `m = 12`, the effective annual rate is about 12.68%, above B’s 12.2%; a nominal rate without its frequency cannot be compared directly.

**8.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 7.2 Time Value of Money (TVM) Basics" (https://openstax.org/books/principles-finance-2e/pages/7-2-time-value-of-money-tvm-basics, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Prerequisite: the time value of money (FIN-009). In light of the article's core idea: Simple interest is calculated only on the original principal; interest is not added to principal.  Also state the boundary or counterexample: Simple interest is calculated only on the original principal; interest is not added to principal.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Simple interest is calculated only on the original principal; interest is not added to principal. 

**11.** Reference answer — Figure 1, "Simple and compound growth over three years". Caption: Figure 1: Growth of 1,000 at 5% under simple and compound interest (teaching assumption, not actual product returns).

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-010-01"></div>

<div data-photo="PH-FIN-010-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Compound interest is interest earned in later periods on interest earned earlier — interest on interest — and future value is FV = PV × (1 + r)^n. The same page contrasts them verbatim: "Simple interest applies to year 1 while compound interest or “interest on interest” applies to year 2." |
| [2] OpenStax | A stated rate must be read with its compounding frequency; a 1.5% monthly rate compounds to an effective annual rate of 19.56% via (1 + 0.015)^12 − 1. |
| [3] Board of Governors of the Federal Reserve System | Footnotes label the conventions verbatim: "Annualized using a 360-day year or bank interest." and "On a discount basis.." The release traces the effective federal funds rate to the Report of Selected Money Market Rates (FR 2420), so these conventions apply to money-market rates. |
| [4] eCFR (Electronic Code of Federal Regulations) | What belongs to the cost of credit reads verbatim "The finance charge is the cost of consumer credit as a dollar amount. It includes any charge payable directly or indirectly by the consumer and imposed directly or indirectly by the creditor as an incident to or a condition of the extension of credit", so a charge imposed as an incident to or condition of the credit is part of the finance charge (the section lists specific exclusions). This section is U.S. disclosure law (part of Regulation Z); no equivalent Chinese or EU disclosure text was retrieved here, so it supports no cross-jurisdiction claim about what a cost figure includes. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Insurance and financial services (% of service imports, BoP)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Logistics performance index: Frequency with which shipments reach consignee within scheduled or expected time (1=low to 5=high)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Tariff rate, applied, simple mean, manufactured products (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Tariff rate, most favored nation, simple mean, manufactured products (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Tariff rate, applied, simple mean, all products (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Tariff rate, applied, simple mean, primary products (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “7.2 Time Value of Money (TVM) Basics.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/7-2-time-value-of-money-tvm-basics> (accessed 2026-10-30)
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “8.4 Stated versus Effective Rates.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/8-4-stated-versus-effective-rates> (accessed 2026-10-30)
3. Board of Governors of the Federal Reserve System. “H.15 Selected Interest Rates.” U.S. Government work, 17 U.S.C. §105 (embedded third-party charts excluded). <https://www.federalreserve.gov/releases/h15/default.htm> (accessed 2026-11-03)
4. Consumer Financial Protection Bureau. “12 CFR §1026.4 Finance charge.” eCFR. U.S. Government work, 17 U.S.C. §105; eCFR states it is not an official legal edition. <https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-A/section-1026.4> (accessed 2026-11-03)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Insurance and financial services (% of service imports, BoP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/BM.GSR.INSF.ZS> (accessed 2026-12-19)
8. World Bank. *Logistics performance index: Frequency with which shipments reach consignee within scheduled or expected time (1=low to 5=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/LP.LPI.TIME.XQ> (accessed 2026-12-19)
9. World Bank. *Tariff rate, applied, simple mean, manufactured products (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.TAX.MANF.SM.AR.ZS> (accessed 2026-12-19)
10. World Bank. *Tariff rate, most favored nation, simple mean, manufactured products (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.TAX.MANF.SM.FN.ZS> (accessed 2026-12-19)
11. World Bank. *Tariff rate, applied, simple mean, all products (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.TAX.MRCH.SM.AR.ZS> (accessed 2026-12-19)
12. World Bank. *Tariff rate, applied, simple mean, primary products (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.TAX.TCOM.SM.AR.ZS> (accessed 2026-12-19)
