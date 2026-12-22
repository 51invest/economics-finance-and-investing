---
lang: en
title: Credit Relationships
slug: credit-relationships
summary: >-
  A credit relationship moves purchasing power across time under contract: the
  lender gives up funds now, and the borrower promises to repay principal and
  interest later. Enforceability, information and collateral decide whether the
  relationship works.
---


## Definition

A credit relationship is a contract between a lender (the creditor) and a borrower (the debtor) that moves purchasing power across time: the lender provides funds now, and the borrower promises to repay the principal with interest later. Principal, interest rate, maturity, repayment schedule, collateral and default terms are its basic elements. A coupon bond is a standardised credit relationship: the coupon is the periodic interest paid, par value is repaid at maturity, and default risk is the risk that payments are delayed or do not occur [2].

## Intuition

A bakery owner borrows 10,000 yuan from a neighbour to buy a delivery van, promising to repay principal and interest in one year. The neighbour lends because three things can be checked: the owner has stable cash flow, the van can generate income, and on default there is an enforceable claim or collateral. Amounts throughout are in yuan (CNY) and are teaching assumptions.

## Formal expression

Under simple interest (a teaching convention):

<div class="formula" role="math" aria-label="Interest equals principal times annual rate times years">Interest = Principal × Annual rate × Years</div>

When principal and interest are paid at maturity:

<div class="formula" role="math" aria-label="Repayment at maturity equals principal plus interest">Repayment at maturity = Principal + Interest</div>

Simple interest ignores compounding and fees. `Years` is measured in years, so a term that is not a whole number of years is converted from months (12 months count as 1 year, 18 months as 1.5 years). Comparisons across loans should use the same annualised basis.

## Example and calculation

A hypothetical loan:

| Item | Amount |
| --- | ---: |
| Principal | 10,000 yuan |
| Annual rate (simple) | 6% |
| Term | 12 months |
| Payment schedule | Principal and interest at maturity |
| Total interest | 600 yuan |
| Repayment at maturity | 10,600 yuan |
| Collateral value at start | 12,000 yuan |
| Collateral value at end (assumed fall) | 7,000 yuan |

Calculation: `10,000 × 6% = 600` yuan; `10,000 + 600 = 10,600` yuan. The loan-to-value ratio is outstanding principal divided by collateral value: initially `10,000 ÷ 12,000 ≈ 83.3%`; if collateral falls to 7,000 yuan while 10,000 yuan of principal is still outstanding, the ratio rises to `10,000 ÷ 7,000 ≈ 142.9%`. The collateral no longer covers the principal, so the lender faces a larger loss.

## Conditions and limits

1. **Enforceability.** Credit rests on contracts, property rights and courts, stated here as this article's own framing of the premise. When a promise is hard to enforce a lender's response is not limited to one option: it can raise the rate, shrink the line, demand collateral or a third-party guarantee, shorten the term, add acceleration and recourse clauses, or simply decline to lend. This article lists these as defensive moves available in principle; whether a given move is enforceable, and at what cost, depends on the jurisdiction, which the article has not checked jurisdiction by jurisdiction, so no claim of universal availability is made.
2. **Information and incentives.** Borrowers know more about their repayment capacity than lenders do, creating adverse selection; after receiving funds they may change how the money is used, creating moral hazard. Screening, disclosure, covenants and collateral are responses.
3. **Repayment capacity comes from cash flow.** Collateral is property the lender can seize or sell when the borrower fails to repay [1], but it cannot replace capacity. If operating cash flow is insufficient, collateral can reduce the loss but cannot prevent default.
4. **Collateral values move.** A fall in collateral values raises the loan-to-value ratio and lowers collateral coverage, and can trigger margin calls or tighter lending, amplifying the credit cycle.
5. **Credit is not equity.** Creditors receive the agreed interest and principal and do not share in a company's growth gains; borrowers keep the residual gain and bear the downside.
6. **Measurement.** The Federal Reserve's G.19 release measures most credit extended to individuals, excluding real-estate-secured loans, and separates revolving from nonrevolving credit [3]. An aggregate does not describe one contract's maturity or risk.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-credit-title-en fig-credit-desc-en" viewBox="0 0 420 190" width="100%">
    <title id="fig-credit-title-en">Timeline of a credit relationship</title>
    <desc id="fig-credit-desc-en">Schematic: 10,000 yuan is lent at the start; principal and interest are repaid in month 12, for 10,600 yuan in total. The amounts are teaching assumptions.</desc>
    <line x1="35" y1="95" x2="385" y2="95" stroke="var(--border)" stroke-width="2"></line>
    <circle cx="55" cy="95" r="7" fill="var(--accent)"></circle>
    <circle cx="375" cy="95" r="7" fill="var(--accent)"></circle>
    <g fill="var(--text)" font-size="11" font-family="inherit" text-anchor="middle">
      <text x="55" y="70">Opening 10,000</text>
      <text x="364" y="70">Maturity 10,600</text>
    </g>
    <g fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">
      <text x="55" y="122">Month 0</text>
      <text x="364" y="122">Month 12</text>
      <text x="210" y="162">Total repayment = 10,000 + 600</text>
    </g>
  </svg>
  <figcaption>Figure 1: Cash-flow timeline of a credit relationship. Amounts are in yuan and are teaching assumptions, not the terms of any real loan.</figcaption>
</figure>

## Common mistakes

- **Credit is trust.** Trust lowers transaction costs, but credit is enforced through contracts and claims. Without enforcement, large long-term financing is hard to sustain.
- **Credit is money.** A loan is the borrower's liability while money is an asset of its holder; they are not the same thing.
- **Collateral removes risk.** Collateral can fall in value and is costly to sell, and claims are subject to priority rules. A secured loan still carries credit risk.
- **Borrowed money is income.** Borrowing adds an asset and a liability at the same time and does not raise net worth; interest is the cost.
- **The quoted rate is the whole cost.** Fees, day-count conventions and compounding change the effective cost, so compare loans on a common annualised basis.

### Decision sheet: credit, principal and interest and collateral on one table

This reconciliation sheet does not start with “worth it” or “not worth it”. Ask when the cash flows occur, who bears which risk, and whether “credit” and “principal and interest” share the same scope. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

The first line is credit: nominal or real, before or after tax, annualised or period value? Is the denominator principal, assets or income? “Credit is trust.” often comes from mixing two denominators. Write the interest basis, the fee convention and the start date before comparing yields.

The second line is the transmission from principal and interest to collateral: fees, tenor, liquidity or credit conditions change one cash flow first, then the result. Order the statement by date, not by percentage; cash arriving today and cash arriving in two days can be two different trades.

FIN-002: The third line is the worked example: copy the dates, amounts, interest basis and fee convention into one cash-flow table and recompute, then change one parameter to see whether the terminal value flips. If a cent is missing, find the date it belongs to; if the fee is charged on the gross balance rather than deducted from the net rate, the terminal value will be lower still.

FIN-002: The fourth line is the refutation: if the fee is charged on assets, the tenor is shortened, the credit spread widens or the liquidity discount grows, does the conclusion reverse? The switch point is the product boundary, not a slogan about the long run.

FIN-002: Put taxes and rights back in. Tax changes the ranking, fees change the terminal value, and early redemption, penalties and guarantees change executability. On one statement, nominal yield, after-tax yield and redemption value must be separate lines.

FIN-002: If only one line can survive, keep the date and amount of the collateral cash flow: when it comes in, when it goes out, and who bears the loss first. Compress the rest, but not this line; it decides whether the trade can actually be executed.

FIN-002: This sheet is not a one-off exercise. Whenever a new number appears, return to the credit or collateral cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

FIN-002: When archiving the sheet for “Credit Relationships”, write the credit and collateral headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

FIN-002: How to use the source: see the full citation at the end of the article. It supports the product definition or calculation convention, not a return promise. Cite author, title, year and access date in full, and do not treat an example number as a market quote.

## Boundary case: How a fall in collateral changes the credit relationship

A loan has principal 10,000 yuan, simple interest of 6% for 12 months, interest of 600 yuan and a repayment of 10,600 yuan. Collateral falls from 12,000 to 7,000 yuan, so the loan-to-value ratio rises from 83.3% to 142.9%. If collateral falls only to 10,500 yuan, LTV is 95.2%: principal is still covered, but the buffer is only 4.8%. If the lender requires a 20% buffer, collateral must be at least 12,500 yuan to bring LTV to 80%.

The conclusion reverses when the borrower has other enforceable assets or stable cash flow: a collateral shortfall does not automatically mean default; recovery depends on guarantees, priority and restructuring capacity. The boundary is that a credit relationship is not a single-variable function of collateral prices. Interest, maturity, information, covenants and enforceability jointly determine the spread.

All numbers are teaching assumptions, not lending advice.

## Related

- Prerequisite: Functions of money (FIN-001).
- Follow-up articles: Bank balance sheets (FIN-003), The Time Value of Money (FIN-009) and Bond rights and cash flows (MKT-004).
- The topic connects to interest rates and risk in finance, bond pricing in markets, and leverage analysis in investing.

The conversion between simple and compound interest, and where each applies, is set out in "Simple and Compound Interest" (FIN-010); the relation between quoted rates and compounding frequency here follows its definitions.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Credit Relationships: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Credit Relationships — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Credit Relationships: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A credit relation</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ship moves…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A credit relatio</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">nship moves</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">purchasing</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">power across</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">time under…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">credit relationsh…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">credit relations</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">hip is a contrac</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">t between a</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">lender (the…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Example and calculation</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">loan: | Item |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">loan: | Item |</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Amount | | ---</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| ---: | |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Principal |…</text>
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
  <figcaption>Figure 2: Credit Relationships — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Credit Relationships: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Credit Relationships: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Enforceability.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Credit is trust.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Credit Relationships — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Credit Relationships: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Credit Relationships: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A credit relationship</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> moves purchasing…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Enforceability.</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Credit is trust.</text>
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
  <figcaption>Figure 4: Credit Relationships — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-002-credit-depth-5-en-t wbf-fin-002-credit-depth-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-002-credit-depth-5-en-t">Domestic credit provided by the financial sector (% of GDP): five countries (2001–2024)</title>
<desc id="wbf-fin-002-credit-depth-5-en-d">World Bank domestic credit provided by the financial sector as a share of GDP; complete annual observations for five countries from 2001 to 2024 (24 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,189.8 58.5,188.8 75.0,189.0 91.6,189.5 108.1,190.8 124.6,191.6 141.1,188.8 157.7,181.1 174.2,179.6 190.7,180.1 207.2,178.1 223.7,176.7 240.3,176.2 256.8,174.3 273.3,173.3 289.8,171.1 306.3,170.2 322.9,168.0 339.4,163.6 355.9,161.5 372.4,170.2 389.0,167.6 405.5,168.9 422.0,170.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,103.7 58.5,100.3 75.0,96.1 91.6,97.4 108.1,96.8 124.6,99.5 141.1,103.0 157.7,100.2 174.2,88.3 190.7,89.2 207.2,85.1 223.7,82.3 240.3,78.4 256.8,76.0 273.3,78.0 289.8,75.5 306.3,73.5 322.9,74.4 339.4,69.4 355.9,56.7 372.4,59.3 389.0,62.8 405.5,64.6 422.0,68.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,215.3 58.5,213.8 75.0,213.3 91.6,213.7 108.1,213.6 124.6,212.4 141.1,211.3 157.7,211.2 174.2,208.6 190.7,208.2 207.2,208.0 223.7,207.4 240.3,206.1 256.8,205.8 273.3,204.3 289.8,203.2 306.3,203.1 322.9,203.3 339.4,201.6 355.9,199.4 372.4,199.9 389.0,200.6 405.5,200.8 422.0,198.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,138.1 58.5,141.1 75.0,134.4 91.6,131.6 108.1,130.1 124.6,125.8 141.1,121.8 157.7,131.5 174.2,127.9 190.7,129.8 207.2,129.2 223.7,128.4 240.3,124.6 256.8,123.6 273.3,124.3 289.8,122.0 306.3,118.1 322.9,123.6 339.4,117.3 355.9,102.4 372.4,97.5 389.0,117.3 405.5,116.2 422.0,113.4"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,156.8 58.5,165.8 75.0,163.8 91.6,160.3 108.1,156.6 124.6,150.9 141.1,150.5 157.7,159.7 174.2,158.7 190.7,158.8 207.2,162.7 223.7,158.9 240.3,158.9 256.8,157.4 273.3,160.0 289.8,159.8 306.3,158.3 322.9,164.2 339.4,164.5 355.9,166.9 372.4,174.7 389.0,176.5 405.5,176.4 422.0,174.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">410.6 % of GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-2.6 % of GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2001</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">Chile</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">Japan</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Mexico</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">United States</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">South Africa</text>
</svg>
  <figcaption>Figure 5: Domestic credit provided by the financial sector (% of GDP): five countries (2001–2024). Unit: % of GDP; sample: 5 countries, complete annual series from 2001 to 2024, 24 annual observations (Chile, Japan, Mexico, United States, South Africa); Source: World Bank Open Data (FS.AST.DOMS.GD.ZS), see source [13]; reproducible data table: docs/data-verification/wb-fin-002-credit-depth.csv.</figcaption>
</figure>

## Exercises

1. **Concept check.** A bank makes a 30-year mortgage of 800,000 yuan at 4.5%, secured by a house. Identify the creditor, debtor, principal and collateral, and explain who bears the loss if house prices fall.
2. **Calculation.** A borrower takes 20,000 yuan at 5% simple interest for 18 months, with principal and interest paid at maturity. What are total interest and total repayment?
3. **Conditions.** A borrower has stable cash flow but no collateral, and the lender demands collateral. What roles can collateral play, and what are its limits?
4. In 100 words, state the core metric in "Credit Relationships", including its denominator and unit.
5. Write "credit" and "principal and interest" as observable variables and name the time gap between them.
6. Find one rule change in "collateral" and explain how it changes sample coverage.
7. In "Credit Relationships": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Credit Relationships": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Credit Relationships": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Source comparison.** Compare source [1], What is collateral?, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
11. **Counterfactual arithmetic.** Choose one key parameter in "Credit Relationships", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Source check (advanced).** In "Credit Relationships", which claim does registered core source [1] ("What is collateral?") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: Functions of money (FIN-001). Using the core concepts of "Credit Relationships", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** The bank is the creditor, the borrower the debtor, the principal 800,000 yuan, the house the collateral. A price fall first reduces collateral coverage. If the borrower defaults, who bears the shortfall is set by the contract and the law of the place: without recourse the lender absorbs most of it, with recourse the borrower still owes the difference. This article only works out the arithmetic of those two arrangements; it does not claim which one applies in China, in any U.S. state, or elsewhere in a given year - recourse rules, foreclosure procedure and tax treatment all need checking against the contract text and local law.

**2.** Taking 18 months as 1.5 years: `20,000 × 5% × 1.5 = 1,500` yuan; repayment is `20,000 + 1,500 = 21,500` yuan.

**3.** Collateral can screen borrowers, strengthen the incentive to repay and reduce recovery losses. Its limits include valuation and disposal costs, legal priority rules and falling collateral prices. Collateral does not eliminate credit risk.

**12.** Reference answer: source [1] is European Central Bank, "What is collateral?" (https://www.ecb.europa.eu/ecb-and-you/explainers/tell-me/html/collateral.en.html, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Prerequisite: Functions of money (FIN-001). In light of the article's core idea: A credit relationship is a contract between a lender (the creditor) and a borrower (the debtor) that moves purchasing power across time: the lender provides funds now, and the borrower prom… Also state the boundary or counterexample: Credit is trust.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-002-01"></div>

<div data-photo="PH-FIN-002-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] European Central Bank | Collateral is an item of value a lender can seize if a borrower fails to repay; a mortgage uses the home as security and the lender can sell it to recover funds. |
| [2] OpenStax | A coupon payment is the periodic interest paid to a bondholder, par value is repaid at maturity, and default risk is the risk that payments are delayed or do not occur. |
| [3] Board of Governors of the Federal Reserve System | The G.19 release measures most credit extended to individuals, excluding real-estate-secured loans, and distinguishes revolving from nonrevolving credit. |
| [4] BIS | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Domestic credit to private sector by banks (% of GDP)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Incidence of malaria (per 1,000 population at risk)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Lifetime risk of maternal death (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Risk of catastrophic expenditure for surgical care (% of people at risk)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Risk of impoverishing expenditure for surgical care (% of people at risk)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Employees-Bottom 40 Percent (%), Female” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | Used to show the scale of credit intermediation relative to output; the measure covers all financial-sector claims on government and the private sector and is not the same as bank loans to firms. |

## Sources

1. European Central Bank. “What is collateral?” <https://www.ecb.europa.eu/ecb-and-you/explainers/tell-me/html/collateral.en.html> (accessed 2026-10-30)
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “Chapter 10 Key Terms.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/10-key-terms> (accessed 2026-10-30)
3. Board of Governors of the Federal Reserve System. “Consumer Credit (G.19).” <https://www.federalreserve.gov/releases/g19/current/default.htm> (accessed 2026-10-30)
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-11-25)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Domestic credit to private sector by banks (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FD.AST.PRVT.GD.ZS> (accessed 2026-12-19)
8. World Bank. *Incidence of malaria (per 1,000 population at risk) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.MLR.INCD.P3> (accessed 2026-12-19)
9. World Bank. *Lifetime risk of maternal death (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.MMR.RISK.ZS> (accessed 2026-12-19)
10. World Bank. *Risk of catastrophic expenditure for surgical care (% of people at risk) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.SGR.CRSK.ZS> (accessed 2026-12-19)
11. World Bank. *Risk of impoverishing expenditure for surgical care (% of people at risk) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.SGR.IRSK.ZS> (accessed 2026-12-19)
12. World Bank. *Employees-Bottom 40 Percent (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.Employee.B40> (accessed 2026-12-19)
13. World Bank. *World Bank Open Data indicator FS.AST.DOMS.GD.ZS: Domestic credit provided by financial sector (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/FS.AST.DOMS.GD.ZS> (accessed 2026-12-21)
