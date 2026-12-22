---
lang: en
title: "Swap Pricing and Structured Tranching"
slug: swaps-pricing-and-structured-tranching
summary: "A swap exchanges two cash-flow streams; a structured product then slices underlying assets into different priority claims. Pricing centres on net present value, counterparty and terms."
---

## Definition

A **swap** is a contract in which two counterparties exchange cash flows on a notional principal. In an interest-rate swap one side pays fixed and receives floating, and the other does the reverse; principal is not exchanged and only sizes the interest. A **structured product** combines a bond, derivatives and special terms into one note, often with tranching, participation, barriers and early redemption. A rating applies to the issuer or a specific tranche, not to principal protection.

## Intuition

A swap is two people exchanging rent: one pays a fixed amount, the other pays a market-linked amount; cash flows are exchanged, not principal. An interest-rate swap turns a floating-rate loan into fixed, or the reverse; a cross-currency swap also exchanges principal and interest. Structured tranching distributes a pool of cash flows in order: senior first, then mezzanine, and only the residual goes to equity. Lower tranches offer higher yields but absorb losses first; a rating is not a safety certificate but a judgment about cash-flow order and collateral.

## Mechanism

Swap pricing discounts both future legs to net present value; the fixed rate is set so initial NPV is zero, after which market rates and credit spreads move it. If one side defaults, the other must replace the trade at reset cost; collateral and netting reduce the loss. A structured note may invest principal in a low-risk asset and use the remaining coupon to buy options; participation caps upside and barriers trigger knock-in or knock-out. Tranching allocates underlying cash flows by priority: subordinated tranches absorb losses first, while senior tranches receive steadier but lower returns [1][3].

## Worked example

Suppose notional is CNY 100 million, the fixed leg is 3.0%, the floating leg is SOFR 2.5%, and settlement is annual. The fixed payer pays CNY 3.0 million and receives CNY 2.5 million, a net payment of CNY 0.5 million. If floating rises to 4.0%, the net receipt is CNY 1.0 million. If rates move against the fixed payer and replacement cost is CNY 4.0 million, collateral calls follow mark-to-market; without collateral the loss exposure is larger. For a structured note with CNY 100 principal, 80% participation and a 10% underlying gain, the coupon is about CNY 8; if the underlying falls 30% and a barrier triggers, principal may be redeemed according to the underlying. These are teaching assumptions.

## Second worked example: net swap cash flow

Suppose a company has a CNY 100 million floating-rate loan, the benchmark is 3.2% and it fears higher rates. It enters a five-year interest-rate swap: pay fixed 4.0%, receive the floating benchmark. In year one, floating stays 3.2%; the loan pays CNY 3.2 million and the swap pays a net CNY 0.8 million, so total interest is CNY 4.0 million — a 4.0% lock. In year two, floating rises to 5.1%; the loan pays CNY 5.1 million and the swap receives CNY 1.1 million, so total interest is still CNY 4.0 million. If floating falls to 2.0%, the loan pays CNY 2.0 million and the swap pays CNY 2.0 million; total interest remains CNY 4.0 million. The swap flattens the outcome but gives up the benefit of falling rates; if the loan is repaid early, the swap notional no longer matches the loan and leaves over-hedge risk. These are teaching assumptions.

## Boundary and mistakes

First, swap notional is not the risk amount; replacement cost and collateral are. Second, netting works only within the same counterparty and master agreement, not automatically across agreements. Third, a structured note's rating is the issuer's credit rating and does not cover market risk. Fourth, participation, caps and barriers truncate returns; underlying performance does not translate linearly into coupon. Fifth, early redemption and liquidity terms can force an exit at an unfavourable time.

## Failure modes

The first failure is treating swap notional as actual risk. A loan may be prepaid, amortise or refinance, so the notional stays fixed while the real exposure falls; the fixed leg then becomes a directional bet. The second is ignoring basis risk: the floating leg may reference a different tenor or market from the actual loan, so the swap's floating receipt does not exactly match the loan's floating payment. The third is underestimating counterparty and collateral risk: without central clearing, a dealer default interrupts the locked cash flow; with collateral, margin calls consume liquidity. The fourth is treating tranche ratings as risk-free: senior tranches can be hit by insufficient cash flow, servicer default or prepayment. The fifth is looking only at senior yield, not at the waterfall triggers and overcollateralisation.

## Three checks

First, do the fixed leg, floating leg, tenor and notional match the actual exposure item by item? Second, what are the waterfall order, triggers, overcollateralisation and servicer of the tranched cash flows? Third, who bears counterparty, collateral, prepayment and basis risk? If one answer is missing, the yield may come from unpriced risk rather than stable arbitrage.

## Adjacent concepts and a counterexample

Swaps are easily confused with futures and forwards. Futures are exchange-cleared, standardised and margined daily; forwards are OTC and exchange one cash flow at maturity; swaps exchange a series of cash flows over a longer tenor and usually do not exchange principal. Counterparty risk, collateral and accounting differ. Tranching is easily confused with covered bonds and ABS: covered bonds have dual recourse, ABS depends on pool cash flow, and tranching slices the same pool into different seniority. A counterexample is 'a high senior rating means no risk': senior tranches can still be hit by insufficient cash flow, servicer default or prepayment; the rating is a judgment about structure and collateral. Another is 'swap notional equals risk': prepayment or amortisation lowers the real exposure, and unchanged notional becomes over-hedge. For structured products, read the waterfall, triggers and overcollateralisation tranche by tranche.

## Scope and limits

This swap and tranching framework applies to structures with standard ISDA terms, collateral arrangements, clear cash-flow waterfalls and triggers. If the counterparty is concentrated, collateral valuation is opaque, or tranche documents let the manager change the pool, senior protection weakens. It does not apply to treating a rating as default probability, nor to static cash flows that ignore prepayment and extension. Read the waterfall, triggers and overcollateralisation, then recompute under prepayment, default and rate shocks; notional is not exposure.

## Related

- MKT-020 Swaps and Structured Products: adjacent main article; read it before this supplement.
- MKT-018 Futures Contracts and Margin: adjacent main article; read it before this supplement.
- MKT-019 Options: Rights, Obligations and Payoffs: adjacent main article; read it before this supplement.
- Background entry points: [15][16]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source note

This article uses U.S. Commodity Futures Trading Commission, Bank for International Settlements, U.S. Securities and Exchange Commission (EDGAR) to check definitions, institutions or measurement conventions; the exact terms, numbers and dates follow the sources [1][2][3].

## What the product is: rights and cash-flow structure

A swap is a contract to exchange cash flows or risk: an interest-rate swap exchanges fixed and floating interest, a credit swap exchanges credit protection, and a total-return swap exchanges underlying return and funding cost. Notional principal is usually not exchanged; net cash flows calculated on the notional are.

The fixed leg pays fixed and receives floating; the floating leg does the opposite. A credit-protection buyer receives payment on a credit event, while the seller receives premium and bears the payment obligation. Structured tranching slices the same asset pool’s cash flows by priority.

| Date/condition | Cash flow | Amount | Currency | Uncertainty |
| --- | --- | ---: | --- | --- |
| T0 signing | No principal exchange | 0 | CNY/USD | Notional and termination terms |
| Each period | Net fixed versus floating leg | Fixed − floating | settlement currency | Reset dates and day-count basis |
| Termination or credit event | Termination payment or protection payout | Mark-to-market or agreed amount | settlement currency | Default and settlement failure |

## Participants, trading, holding and exit

Participants include dealers, corporates and non-financial clients, clearing houses, collateral managers, credit-protection buyers and sellers, special-purpose vehicles and tranche investors. Dealers quote and hedge, clearing houses centralise clearing, and SPVs hold the asset pool and allocate cash flow by tranche.

Swaps can be bilateral or centrally cleared. Holding requires paying or receiving net amounts, posting collateral and handling resets; exit can be a reverse trade, assignment, compression or termination. Structured products also face prepayments, defaults and tranche ordering.

## Costs, risks and terms and documents

Costs: Bid-ask spread, clearing fees, collateral funding, legal and documentation costs, termination fees and structuring fees. Collateral cost is often ignored but materially changes the effective return.

Risks: Counterparty, basis, collateral and rehypothecation, reset, credit-event, model, tranche-ordering and documentation risk. Notional principal is not the actual risk exposure; net exposure and collateral are.

Terms: Key documents are the ISDA master agreement, confirmation, credit support annex, clearing rules and structured issuance documents. Check notional, reset dates, day-count basis, credit-event definitions, priority and termination terms.

## The product family: seven instruments, their mechanics and limits

### Interest-rate basis and cross-currency swaps: benchmarks, principal and basis

**Definition.** An interest-rate basis swap exchanges two floating benchmarks, for example paying three-month SOFR and receiving one-month SOFR plus a basis. A cross-currency swap exchanges principal and interest in two currencies, usually at the spot rate at inception and the same rate at maturity, with a cross-currency basis added to one floating leg [1][5]. The basis is not a fixed fee; it is a spread that folds funding, liquidity and credit differences between two money markets into a quoted number.

**Mechanism.** Interest-rate basis comes from mismatches in benchmark, tenor and reset dates: a loan reprices at one-month rates while the swap settles at three-month rates, so the two rates do not move in lockstep. Cross-currency basis comes from funding supply and demand: when one market needs to swap into dollars, it may pay a premium for dollar funding, pushing the basis away from zero. Exchanging principal locks the principal leg at the inception exchange rate, but each interest leg is still paid in its own currency, so interest remains exposed to FX; a wider basis changes the swap's mark-to-market and termination cost [5].

**Example.** A company has a $100 million loan paying one-month SOFR at 4.0% plus 80 bp, or $4.8 million a year. It enters a basis swap: receives one-month SOFR plus 20 bp ($4.2 million) and pays three-month SOFR at 4.2% ($4.2 million). Loan plus swap still costs $4.8 million, equal to three-month SOFR 4.2% plus 60 bp. If the basis falls from +20 bp to −10 bp, the received leg becomes $3.9 million and the total becomes $5.1 million, equal to three-month SOFR plus 90 bp; the loan's 80 bp credit spread has not disappeared, it has been magnified or reduced by the basis. Cross-currency example: A pays €90 million and receives $100 million at 1.1111 at inception; during the term it pays dollar SOFR 4% ($4 million) and receives €STR 2% plus 25 bp (€2.025 million), then re-exchanges principal at 1.1111 at maturity. Principal FX is locked; interest still translates at the prevailing rate. These are teaching assumptions.

**Boundary.** A basis swap does not remove the loan's credit spread or turn floating into fixed; a cross-currency swap locks principal FX but not interest FX, and does not remove counterparty or collateral risk. The basis can stay away from zero for a long time; a negative basis is not a risk-free arbitrage, because an arbitrageur must use balance sheet and bear funding and credit risk [5]. Quotes and principal-exchange conventions differ by jurisdiction and clearing venue, so the product name alone is not enough.

### Total-return and commodity swaps: the funding leg and a fixed price

**Definition.** In a total-return swap (TRS), one side receives the reference asset's total return (price change plus income) and the other receives a floating funding rate plus a spread; the reference can be a bond, an index or a basket. A commodity swap exchanges a fixed price for a floating commodity price on an agreed quantity, settled in cash or, if the terms say so, by physical delivery [1].

**Mechanism.** A TRS splits "owning the asset" into two legs: the total-return leg replicates the asset's return, and the funding leg makes the cost of capital explicit. A dealer can hedge the reference with cash or futures, while an investor gets leveraged exposure without putting the asset on its own balance sheet. A commodity swap strips price risk from production or procurement cost, but grade, location, delivery month and transport cost remain in the physical leg; the fixed price locks only the agreed specification, not every commodity risk [1].

**Example.** A TRS has $10 million notional, reference total return of 8% (6% price plus 2% income) and a funding leg of SOFR plus 50 bp, or 5.5%. The total-return receiver collects $800,000, pays $550,000 and nets $250,000. If the reference total return is −10%, the receiver pays $1 million plus $550,000 funding, a net $1.55 million; leverage magnifies the cost of a wrong directional call. Commodity swap: a producer swaps 100,000 barrels at a fixed $70 against a floating $75. It receives $7.0 million fixed and pays $7.5 million floating, a net $0.5 million payment; selling the physical barrel at $75 brings $7.5 million, so the total is still $7.0 million. If the floating price falls to $65, the swap pays the producer $0.5 million and the physical sale brings $6.5 million, again $7.0 million. These are teaching assumptions, before fees and margin.

**Boundary.** A TRS is not ownership: voting rights, dividend tax, custody and funding can differ, and corporate actions or restructurings change the amount payable. A commodity swap does not guarantee physical supply and does not remove basis, quality, location or transport risk; counterparty default, collateral and margin calls remain separate. The "fixed price" applies only to the quantity, grade, location and settlement method in the terms; a different delivery point is not the same price.

### Credit default swaps: premium, credit event and recovery

**Definition.** In a credit default swap (CDS), the protection buyer pays a premium and the protection seller pays on a defined credit event; settlement can be cash based on recovery or physical delivery of an agreed obligation. The contract must specify the reference entity, reference obligation, seniority, tenor, credit-event definitions and settlement method [4][14]. A CDS is not an insurance policy; it is a bilateral or cleared derivative whose protection is defined by its terms, not by the word "default".

**Mechanism.** The premium is usually notional times spread, paid annually. After a credit event, an auction or agreement sets recovery, and the seller pays notional minus recovery or delivers obligations for par. The CDS spread moves with credit quality, liquidity, the risk-free rate and counterparty risk; the spread between CDS and the same issuer's bonds is a basis, affected by the reference obligation, deliverable obligations and clearing rules. When reference obligations are not standardised, two CDS on the same entity may not offset perfectly; this is why ISDA promotes standard reference obligations [14].

**Example.** A $10 million CDS at 150 bp costs the protection buyer $150,000 a year; after two event-free years it has paid $300,000. If a credit event occurs with 40% recovery, cash settlement pays $6 million; the buyer's bond has also fallen by about $6 million, so the payout offsets most of the loss, while premium and basis remain costs. The seller collects $300,000 and pays $6 million on the event. If no event occurs, the buyer loses $300,000 and the seller gains $300,000. These are teaching assumptions, before upfront, funding and tax.

**Boundary.** A CDS covers only the credit events listed in its terms; a downgrade, wider spread or weaker liquidity need not trigger payment. Restructuring, reference-obligation substitution and deliverable obligations can split "the same issuer" into different risks. The buyer still bears the seller's counterparty risk; the seller bears gap and concentration risk. A CDS is not bond insurance, and a sovereign CDS spread is not a default probability.

### Credit indices: a basket of CDS, rolling series and basis

**Definition.** CDX and iTraxx are tradable CDS indices: CDX covers North America and emerging markets, while iTraxx covers Europe, Asia, the Middle East and Africa. Rules select a basket of single-name CDS, a new series rolls every six months, and several tenors and tranches exist [6][7]. The index spread is a weighted combination of component spreads, not one issuer's credit spread.

**Mechanism.** A protection buyer pays the index spread and receives protection on credit events in the basket; a seller collects the spread and bears event payouts on any name. The index rolls every six months, so old and new series have different constituents and liquidity; credit events settle by auction and the affected name is removed or handled under the rules. An index can also be sliced into tranches that allocate the same basket's credit risk by priority [6]. When the index spread widens, a protection buyer earns mark-to-market gains but keeps paying carry.

**Example.** A $10 million five-year CDX investment-grade index at 60 bp costs a protection buyer $60,000 a year. If the spread widens 10 bp and risk duration is about 4.5, the buyer's mark-to-market gain is about 10 bp × 4.5 × $10 million = $45,000, but one year of carry is still $60,000; with an unchanged spread the carry is negative. If one name in the basket has a credit event, settlement follows the auction; the index does not lose everything on one default, nor is it immune to loss. These are teaching assumptions.

**Boundary.** An index is a basket, not a single-name CDS and not a bond fund; there is a basis between the index and a cash portfolio in constituents, tenor, seniority and liquidity, so the index spread cannot price the portfolio directly. New versus old series, tranching, auction rules and credit-event definitions all change the result; index liquidity does not mean every component can be hedged at any time.

### Inflation tools: TIPS, breakevens and inflation swaps

**Definition.** TIPS are US Treasury inflation-linked bonds: principal is adjusted by CPI, coupon is paid on adjusted principal, and at maturity the original principal is repaid even if deflation has reduced adjusted principal [8]. Breakeven inflation is the nominal Treasury yield minus the TIPS real yield, the inflation rate at which the two returns equal [9]. An inflation swap exchanges a fixed inflation rate for realised CPI inflation, usually with net settlement at maturity; caps and floors truncate the payoff [10].

**Mechanism.** TIPS link principal and coupon to CPI, so the investor bears real-rate, liquidity, tax and CPI-definition risk rather than nominal purchasing-power risk. Breakeven is not a pure inflation forecast: it contains an inflation risk premium and a TIPS liquidity premium, so it can sit above or below true expectations [9]. An inflation swap nets the fixed and floating legs at maturity; the floating leg references non-seasonally adjusted CPI and has an indexation lag of about three months, so TIPS, zero-coupon inflation swaps and year-on-year inflation swaps do not cover the same period [10].

**Example.** A $100,000 TIPS with a 2% real coupon and 4% CPI over a year has adjusted principal of $104,000 and pays $2,080 of coupon; if CPI falls 4%, the coupon is $1,920 on $96,000 principal, but the maturity principal still has a $100,000 floor [8]. A nominal Treasury at 4.5% and a TIPS real yield at 2.0% imply a 2.5% breakeven; if realised inflation is 3.5%, the TIPS return beats the nominal Treasury by about one percentage point. A $10 million inflation swap receiving fixed 2.5% and paying realised 3.5% pays 1%, or $100,000; at 1.5% realised it receives $100,000. These are teaching assumptions, before tax, fees and lag months.

**Boundary.** Breakeven is not an inflation forecast and 2.5% is not a promise for future CPI; the inflation risk premium and liquidity premium drive a wedge [9]. TIPS have a deflation floor at maturity, but coupon falls with adjusted principal during the term, and inflation adjustments can be taxable in the year they accrue [8]. Inflation swaps carry counterparty, collateral, index-lag and CPI-definition risk; caps and floors truncate the payoff and can create opportunity cost when inflation lands outside the range.

### Structured notes: principal protection, participation and barriers

**Definition.** A structured note is a security combining a debt instrument with embedded derivative terms; returns can be linked to equities, indices, rates, commodities or FX, and common terms include principal protection, participation, caps, knock-in barriers, autocalls and worst-of features [11]. Principal protection is usually protection at maturity and only as good as the issuer (and any guarantor); it is not deposit insurance and not a promise of par at any time [11].

**Mechanism.** The note uses a fixed-income component to carry principal and conditional coupons and uses the remainder to buy or sell options, producing participation, caps and barriers. The participation rate determines how much of the underlying gain reaches the investor; a cap cuts the excess; a knock-in changes the maturity payout after the underlying breaches a level; an autocall ends the note early on an observation date. The issuer sets the issue price above its estimated value, with the difference covering selling, structuring and hedging costs, so a secondary sale can start at a discount [11].

**Example.** A $100,000 three-year note has principal protection at maturity subject to the issuer, 50% participation, a 20% cap on the index gain and a 70% knock-in. If the index rises 30%, participation is calculated on the 20% cap, giving 10% and $110,000 at maturity. If the index falls 40% and breaches the 70% knock-in, the note may pass through the decline one-for-one and pay $60,000; if it falls 25% without breaching the barrier, it may still repay $100,000. If the note autocalls on the first observation date, the issuer redeems at the agreed price and the investor receives principal plus the conditional coupon but loses further participation. These are teaching assumptions, before fees and tax.

**Boundary.** "100% principal protection" holds only at maturity and only if the issuer performs; early sale, issuer default, worst-of terms or a knock-in can all put principal below par [11]. A rating is a credit rating of the issuer or a tranche, not a guarantee of the underlying, the barrier or liquidity; a worst-of note pays on the worst-performing member of a basket, not the average [12]. A structured note is not a deposit and not ownership of the reference asset; issue price, secondary price and estimated value are three different numbers.

### CFDs and path dependence: margin, financing and close-out

**Definition.** A contract for difference (CFD) gives the holder long or short exposure to the price, level or value of an underlying and settles in cash; ESMA's definition distinguishes it from options, futures, swaps and forward rate agreements [13]. The investor does not own the underlying, settles the price difference with the broker or counterparty, and maintains the position through margin and financing terms.

**Mechanism.** CFD leverage makes notional exposure much larger than margin: a small adverse move can consume most of the equity, and the broker closes positions when margin falls below the maintenance level; holding overnight also incurs or earns financing, with spread and slippage on top [13]. Path dependence means the result depends not only on the final price but on the route: a temporary decline can trigger a close-out even if price later returns to the starting point; a gap can jump past a stop; autocalls, knock-ins and worst-of notes also write the path into their terms. A CFD's terminal payoff looks linear, but margin and financing make it path-dependent in practice.

**Example.** An account has $10,000 equity and buys a $100,000 index CFD at 10:1 leverage. A 5% fall loses $5,000 and leaves $5,000 equity; a 10% fall loses $10,000 and wipes out the account; if the broker closes at the maintenance margin, the account can be shut before a rebound. Financing at 5% on $100,000 is about $5,000 a year, half the account equity, before spread and slippage. If price first falls 12%, triggers a close-out, then rebounds 15%, the investor is already out. These are teaching assumptions, before tax and the exact overnight-financing convention.

**Boundary.** A CFD is not share ownership: there is no voting right, dividend or shareholder claim, the counterparty is the broker, and the investor bears broker credit risk. Leverage caps, close-out thresholds, negative-balance protection and sales restrictions vary by jurisdiction; the EU's 30:1 to 2:1 caps are not a global rule [13]. Negative-balance protection is not universal, and a CFD is not a substitute for long-term savings.

The common test for all seven is three questions: what risk is exchanged, whether settlement is principal, net or margin, and which risk remains in the cash asset or on the balance sheet. The same name does not mean the same terms; reading the documents matters more than memorising labels.

## Figures in plain language

The four figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Swap Pricing and Structured Tranching: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Swap Pricing and Structured Tranching — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Swap Pricing and Structured Tranching: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A swap exchanges</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">two cash-flow…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A swap exchanges</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> two cash-flow</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">streams; a</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">structured</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">product then…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">swap is a contrac…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">swap is a</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">contract in</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">which two</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">counterparties…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose notional</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">is CNY 100…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose notional</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> is CNY 100</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">million, the</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">fixed leg is</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">3.0%, the…</text>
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
  <figcaption>Figure 1: Swap Pricing and Structured Tranching — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Swap Pricing and Structured Tranching: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Swap Pricing and Structured Tranching: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, swap notional is not</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the risk amount;</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">replacement cost and</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">collateral are.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, swap notional is not</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the risk amount;</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">replacement cost and</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">collateral are.…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 2: Swap Pricing and Structured Tranching — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Swap Pricing and Structured Tranching: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Swap Pricing and Structured Tranching: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A swap exchanges two</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cash-flow streams; a…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, swap notional</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is not the risk…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, swap notional is not the</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">risk amount; replacement cost…</text>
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
  <figcaption>Figure 3: Swap Pricing and Structured Tranching — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-037-swaps-pricing-and-structured-tranching-example-title fig-037-swaps-pricing-and-structured-tranching-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-037-swaps-pricing-and-structured-tranching-example-title">Three-row worked example: Interest-rate swap: fixed leg, floating leg and net</title>
    <desc id="fig-037-swaps-pricing-and-structured-tranching-example-desc">Reading path: three rows give the key number, unit and worked-example condition; not market data.</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Three-row worked example</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Units as labelled; sample is the article’s teaching assumption</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Fixed leg paid</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">3.0m CNY</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">100m × 3.0%</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Floating leg received</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">2.5m CNY</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">100m × 2.5%</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Net paid</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">500k CNY</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">3.0 − 2.5</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">A relationship illustration only; not a forecast or investment advice</text>
  </svg>
  <figcaption>Figure 4：Read the swap on a net basis, not the notional。Units as labelled; sample is the article’s teaching assumption, not market or statistical data; it only illustrates the quantitative relationship.</figcaption>
</figure>

## Exercises

1. **Concept check:** Concept check: why is swap notional not the maximum loss?
2. **Calculation:** Calculation: notional CNY 100 million, fixed 3.0%, floating 2.5%. What is the annual net settlement?
3. **Boundary:** Boundary: why is a structured note's rating not principal protection?
4. **Source check (advanced).** In "Swap Pricing and Structured Tranching", which claim does registered core source [1] ("Swaps Report Data Dictionary") support? State the claim and give two checks for the source's currency and definition.
5. **Cross-article synthesis (advanced).** The Related section notes: MKT-020 Swaps and Structured Products: adjacent main article; read it before this supplement. Using the core concepts of "Swap Pricing and Structured Tranching", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
6. **Concept check.** In 2–3 sentences, explain the core concept of "Swap Pricing and Structured Tranching" and state one assumption or boundary.
7. **Figure check.** Read Figure 1 of "Swap Pricing and Structured Tranching": Swap Pricing and Structured Tranching: mechanism chain. Describe what it shows (object, unit or sample) and one relationship visible in it.
8. **Summary check (1).** In 2–3 sentences, restate the central question and conclusion of "Swap Pricing and Structured Tranching", and note one limitation.
9. **Summary check (2).** In 2–3 sentences, restate the central question and conclusion of "Swap Pricing and Structured Tranching", and note one limitation.
10. **Summary check (3).** In 2–3 sentences, restate the central question and conclusion of "Swap Pricing and Structured Tranching", and note one limitation.
11. **Summary check (4).** In 2–3 sentences, restate the central question and conclusion of "Swap Pricing and Structured Tranching", and note one limitation.

<details>
<summary>Suggested answers</summary>

**1.** Notional only sizes interest; actual risk is replacement cost after rate moves plus default loss. Collateral reduces but does not eliminate it.

**2.** Fixed pays CNY 3.0 million, floating receives CNY 2.5 million, so net payment is CNY 0.5 million.

**3.** The rating applies to the issuer or another tranche and does not cover underlying falls, barrier triggers or liquidity risk; principal can be reduced under the terms.

**4.** Reference answer: source [1] is U.S. Commodity Futures Trading Commission, "Swaps Report Data Dictionary" (https://www.cftc.gov/MarketReports/SwapsReports/DataDictionary/index.htm, accessed 2026-11-05), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**5.** Reference answer: MKT-020 Swaps and Structured Products: adjacent main article; read it before this supplement. In light of the article's core idea: A swap is a contract in which two counterparties exchange cash flows on a notional principal.  Also state the boundary or counterexample: A swap is a contract in which two counterparties exchange cash flows on a notional principal.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**6.** Reference answer: A swap is a contract in which two counterparties exchange cash flows on a notional principal. 

**7.** Reference answer — Figure 1, "Swap Pricing and Structured Tranching: mechanism chain". Caption: Figure 1: Swap Pricing and Structured Tranching — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.

**8.** Reference answer: A swap exchanges two cash-flow streams; a structured product then slices underlying assets into different priority claims. Pricing centres on net present value, counterparty and terms.

**9.** Reference answer: A swap exchanges two cash-flow streams; a structured product then slices underlying assets into different priority claims. Pricing centres on net present value, counterparty and terms.

**10.** Reference answer: A swap exchanges two cash-flow streams; a structured product then slices underlying assets into different priority claims. Pricing centres on net present value, counterparty and terms.

**11.** Reference answer: A swap exchanges two cash-flow streams; a structured product then slices underlying assets into different priority claims. Pricing centres on net present value, counterparty and terms.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-037-01"></div>

<div data-photo="PH-MKT-037-02"></div>

<div data-photo="PH-MKT-037-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Commodity Futures Trading Commission | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Swap Pricing and Structured Tranching"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. The same page also lists total-return swaps and other commodity categories, including commodity swaps, used for the product-family table. |
| [2] Bank for International Settlements | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Swap Pricing and Structured Tranching"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] U.S. Securities and Exchange Commission (EDGAR) | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Swap Pricing and Structured Tranching"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] U.S. Commodity Futures Trading Commission | Defines credit default swaps, commodity swaps, currency swaps and basis swaps; it is a glossary, not specific contract terms, default probabilities or valuations. |
| [5] Bank for International Settlements | During the 2007 money-market turmoil, non-US financial institutions used swap markets to cover dollar funding shortages, pushing cross-currency basis away from covered interest parity and impairing liquidity; the article uses this only to explain the source of basis, not as a current quote. |
| [6] S&P Global | CDX is a family of tradable CDS indices covering North America and emerging markets; it rolls semi-annually in March and September, component credit events such as bankruptcy and failure to pay settle via auctions, and tranches, options and first-to-default baskets can trade. |
| [7] S&P Global | iTraxx covers Europe, Asia, the Middle East and Africa; the European benchmark has 125 equally weighted names and Crossover has 75 sub-investment-grade names; tenors are 3, 5, 7 and 10 years, with a new series every six months based on liquidity, while Asia-Pacific typically trades five years. |
| [8] TreasuryDirect | TIPS principal rises with CPI and falls with deflation; coupon is paid semiannually on adjusted principal; at maturity the investor receives the greater of adjusted or original principal; inflation adjustments may affect federal taxes. |
| [9] Board of Governors of the Federal Reserve System | The difference between the TIPS real yield and the same-maturity nominal yield gives breakeven inflation or inflation compensation; it is a gauge of inflation expectations and may also be driven by risk premiums. |
| [10] Board of Governors of the Federal Reserve System, Finance and Economics Discussion Series 2023-061 | Inflation swaps are OTC derivatives in which the buyer pays a fixed rate and receives realised inflation, with net cash flows at maturity; the fixed rate can contain an insurance or risk premium; the floating leg references non-seasonally adjusted CPI with a three-month indexation lag, covering t−3 to t+9. |
| [11] U.S. Securities and Exchange Commission | Structured notes combine a bond component and an embedded derivative, with returns linked to indices, equities, rates, commodities or FX; principal protection is subject to issuer credit risk; the issue price may exceed estimated value; participation, caps, knock-ins, calls and liquidity terms change the payoff. |
| [12] FINRA | FINRA announced a 2026 review of firms’ practices and concentration in non-principal-protected “worst-of” structured notes; worst-of payoffs depend on the worst-performing reference asset in a basket, and concentrated holdings magnify losses. |
| [13] European Securities and Markets Authority | ESMA defines a CFD as a derivative other than an option, future, swap or forward rate agreement that gives long or short exposure to the price, level or value of an underlying and is cash settled; leverage caps range from 30:1 to 2:1 by underlying volatility, alongside restrictions on incentives and negative-balance protection. |
| [14] International Swaps and Derivatives Association, Inc. | Best practices for single-name CDS confirmations regarding the reference obligation or standard reference obligation; CDS on the same reference entity and seniority but different reference obligations may not offset perfectly, and the standard reference obligation reduces that mismatch. |
| [15] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [16] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [17] World Bank | The World Bank World Development Indicators series “Net financial flows, IDA (NFL, current US$)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [18] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, WFP to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [19] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, DANIDA to Afghanistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [20] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, BEI to Albania (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [21] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, AFD to Burkina Faso (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Commodity Futures Trading Commission. *Swaps Report Data Dictionary*. U.S. Commodity Futures Trading Commission. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.cftc.gov/MarketReports/SwapsReports/DataDictionary/index.htm> (accessed 2026-11-05)
2. Bank for International Settlements. *OTC derivatives statistics at end-June 2025*. Bank for International Settlements. BIS terms: non-commercial download, display and redistribution allowed with attribution. <https://www.bis.org/publ/otc_hy2512.htm> (accessed 2026-11-05)
3. BofA Finance LLC; Bank of America Corporation. *Notes Linked to One or More Common Equity Securities (424B2 product supplement)*. U.S. Securities and Exchange Commission (EDGAR). U.S. public information; copying and further distribution allowed. <https://www.sec.gov/Archives/edgar/data/1682472/000119312522315468/d427660d424b2.htm> (accessed 2026-10-30)
4. U.S. Commodity Futures Trading Commission. *CFTC Glossary*. U.S. Commodity Futures Trading Commission. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.cftc.gov/LearnAndProtect/EducationCenter/CFTCGlossary/index.htm> (accessed 2026-11-24)
5. Naohiko Baba; Frank Packer; Teppei Nagano. *The spillover of money market turbulence to FX swap and cross-currency swap markets*. Bank for International Settlements. BIS terms: non-commercial download, display and redistribution allowed with attribution. <https://www.bis.org/publ/qtrpdf/r_qt0803h.pdf> (accessed 2026-11-24)
6. S&P Dow Jones Indices. *CDX: Tradable CDS Indices*. S&P Global. © 2026 S&P Global. All rights reserved. Linked summary only.. <https://www.spglobal.com/spdji/en/indices/products/markit-cdx.html> (accessed 2026-11-24)
7. S&P Dow Jones Indices. *iTraxx: Tradable CDS Indices*. S&P Global. © 2026 S&P Global. All rights reserved. Linked summary only.. <https://www.spglobal.com/spdji/en/indices/products/markit-itraxx.html> (accessed 2026-11-24)
8. U.S. Department of the Treasury. *Treasury Inflation-Protected Securities (TIPS)*. TreasuryDirect. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.treasurydirect.gov/marketable-securities/tips/> (accessed 2026-11-24)
9. Board of Governors of the Federal Reserve System. *TIPS Yield Curve and Inflation Compensation*. Board of Governors of the Federal Reserve System. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.federalreserve.gov/data/tips-yield-curve-and-inflation-compensation.htm> (accessed 2026-11-24)
10. Anthony M. Diercks; Colin Campbell; Steve Sharpe; Daniel Soques. *The Swaps Strike Back: Evaluating Expectations of One-Year Inflation*. Board of Governors of the Federal Reserve System, Finance and Economics Discussion Series 2023-061. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.federalreserve.gov/econres/feds/files/2023061pap.pdf> (accessed 2026-11-24)
11. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. *Investor Bulletin: Structured Notes*. U.S. Securities and Exchange Commission. U.S. public information; copying and further distribution allowed. <https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_structurednotes> (accessed 2026-11-24)
12. FINRA. *FINRA Announces Review of Higher-Risk Structured Products*. FINRA. © 2026 FINRA. All rights reserved. Linked summary only.. <https://www.finra.org/media-center/newsreleases/2026/finra-announces-review-higher-risk-structured-products> (accessed 2026-11-24)
13. European Securities and Markets Authority. *Additional information on the agreed product intervention measures relating to contracts for differences and binary options*. European Securities and Markets Authority. © European Securities and Markets Authority. Cited and linked only; no reproduction.. <https://www.esma.europa.eu/sites/default/files/library/esma35-43-1000_additional_information_on_the_agreed_product_intervention_measures_relating_to_contracts_for_differences_and_binary_options.pdf> (accessed 2026-11-24)
14. International Swaps and Derivatives Association, Inc.. *Best Practices for Single-name Credit Default Swap Confirmations Regarding Reference Obligation or Standard Reference Obligation*. International Swaps and Derivatives Association, Inc.. © 2024 International Swaps and Derivatives Association, Inc. All rights reserved. Linked summary only.. <https://www.isda.org/a/UDQgE/ISDA-Best-Practices-for-Single-name-RO-SRO-CDS-Confirmation-091824.pdf> (accessed 2026-11-24)
15. U.S. Commodity Futures Trading Commission. “Commitments of Traders reports.” <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)

16. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
17. World Bank. *Net financial flows, IDA (NFL, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.NFL.MIDA.CD> (accessed 2026-12-19)
18. World Bank. *International aid disbursed to basic education, WFP to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.17_ETH.BAS.AID.WFP> (accessed 2026-12-19)
19. World Bank. *International aid disbursed to basic education, DANIDA to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_AFG.BAS.AID.DANIDA> (accessed 2026-12-19)
20. World Bank. *International aid disbursed to basic education, BEI to Albania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_ALB.BAS.AID.BEI> (accessed 2026-12-19)
21. World Bank. *International aid disbursed to basic education, AFD to Burkina Faso (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.2_BFA.BAS.AID.AFD> (accessed 2026-12-19)
