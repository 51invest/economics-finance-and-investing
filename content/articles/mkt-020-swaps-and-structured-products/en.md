---
lang: en
title: Swaps and Structured Products
slug: swaps-and-structured-products
summary: Swaps exchange cash flows rather than principal, while structured products combine debt with derivative terms; both depend on counterparties, collateral and offering documents.
---


## What the product is

A swap is an agreement to exchange cash flows over time, usually based on a notional principal that is not necessarily exchanged. A plain interest rate swap exchanges fixed and floating payments; a currency swap involves different currencies, principal and interest. Structured products combine debt with derivative terms so the return is linked to rates, currencies, equities or indices. BIS data show that at end-June 2025 global OTC derivatives notional was $846 trillion and gross market value was $21.8 trillion, with interest rate derivatives at 79% of notional[2]. Notional is neither a loss nor exchanged principal.

## Rights, obligations and cash flows

| Role | Right or obligation | Cash flow | Main risk and rate direction |
| --- | --- | --- | --- |
| Fixed-rate payer | Pays fixed, receives floating | Net difference | Counterparty credit, rates; gains if rates rise, loses if they fall |
| Floating-rate payer | Pays floating, receives fixed | Net difference | Counterparty credit, rates; gains if rates fall, loses if they rise |
| Note investor | Holds the issuer's debt | Principal, conditional coupon, redemption | Issuer credit, underlying, liquidity |

The table sets out the same arrangements as flows over time; the amount column uses expressions or document terms, not market data:

| Time or condition | Cash flow | Amount | Currency | Uncertainty |
| --- | --- | --- | --- | --- |
| Swap reset date | Reset the floating leg to the reference rate | Notional × (floating − fixed) × period | Notional currency | The reference rate and spread are only known at reset |
| Fixed-rate payer | Pay fixed, receive floating, settle the net difference | Net difference; principal is usually not exchanged | Notional currency | Rate direction: benefits when rates rise, loses when they fall; counterparty credit |
| Currency swap | Exchange principal and interest in two currencies | Principal and interest computed separately per currency | Both currencies | FX movement changes the real exposure; both legs must be performed |
| Hold a structured note | Receive principal at maturity, or lose part or all of it on the stated conditions | Face amount; conditional coupon and redemption per the pricing documents | Issue currency | Issuer and reference-asset risk; issuer credit is not collateral for the asset |
| Exit early | Sell on the secondary market or put to the issuer | Market price − spread, or per the put terms | Trading currency | Thin liquidity; the price can sit well below face, and the issuer may not quote |
| Clearing a derivative | Post margin and mark to market daily | Notional × margin rate | Contract settlement currency | Margin calls and liquidation; uncleared OTC trades rely on collateral or credit |

Same-currency interest rate swaps with matching payment dates usually settle one net interest payment; a currency swap may exchange principal. The amount payable at maturity may be less than, equal to or greater than the principal [3], so whether a note protects principal depends on its terms; where protection is stated it normally also requires holding to maturity and performance by the issuer and, if any, the guarantor [3].

## Example

Assume a five-year interest rate swap with $10 million notional, 4.0% fixed and 3.5% floating in year one, paid annually with both legs netted on the same date. The fixed leg is 10,000,000 × 4.0% = $400,000 and the floating leg 10,000,000 × 3.5% = $350,000, so the fixed-rate payer nets 0.5%, or $50,000; if floating is 4.5% ($450,000) in year two, the fixed-rate payer receives a net $50,000. Assume a one-year note with $100,000 principal, 100% of principal at maturity conditional on holding to maturity and issuer performance, and 50% participation in index gains. A 10% index gain redeems 100,000 + 50% × 10% × 100,000 = $105,000; a fall redeems $100,000; issuer default may cause a loss of part or all of the principal. Hypothetical, before fees.

## Margin and collateral

Cleared swaps typically require initial margin and face variation margin calls, while OTC swaps govern collateral and close-out netting through the credit support annex to the master agreement - this is this article's description of market structure, none of the three registered sources supplies these definitions, and the operative rules are those of the clearing house and the annex. Note investors post no margin but bear what this article calls embedded leverage (the payoff scales with the linked asset), issuance costs and market discounts.

## Participants and venues

Dealers, corporates, funds, banks, clearinghouses and regulators; structured products also involve issuers, underwriters and custodians. Standardized swaps can be cleared; non-standard swaps remain mostly OTC.

## Trading, holding and exit

Swaps can be held to maturity, terminated early or reversed, with a termination amount set by agreement. Notes are usually held to maturity; the secondary market may be illiquid, and early sale may fetch less than principal.

## Costs and risks

Spreads, financing, collateral, clearing and taxes. Risks include market, credit, liquidity, basis, early termination, complexity, underlying performance, issuer default and regulation.

## Terms and documents

Swaps follow the master agreement, confirmation, credit support annex and clearing rules; structured products follow the prospectus, product supplement and risk factors. Check notional, tenor, reference rate, payment frequency, protection, redemption and fees.

## Comparison and boundaries

| Instrument | Structure | Principal exchange | Main risks |
| --- | --- | --- | --- |
| Interest rate swap | Exchange interest cash flows | Usually none | Rates, counterparty |
| Currency swap | Exchange principal and interest in different currencies | Usually yes | FX, counterparty |
| Structured note | Debt plus derivative terms | Investor pays principal | Issuer credit, underlying, liquidity |

A swap is a long-term, customizable cash-flow exchange; a futures contract is standardized. A structured note is neither direct ownership of the underlying nor a deposit; principal protection depends on issuer credit and holding to maturity.

Two conventions here come from two regulators: the CFTC describes an interest-rate swap as resting on a reference rate, for example exchanging fixed for floating payments, and the offering document on SEC EDGAR records the structured note as an unsecured senior debt obligation of BofA Finance LLC [1][3].

## The swap and structured-product family

Swaps and structured products are not one instrument. Four questions sort the common types: what risk is exchanged, whether principal is exchanged, how settlement works, and who is the counterparty.

| Instrument | Exchanges or links to | Principal | Main risks |
| --- | --- | --- | --- |
| Interest-rate basis and cross-currency swaps | Two floating benchmarks; interest and principal in two currencies | Cross-currency usually exchanges principal | Basis, FX, counterparty and collateral [1][5] |
| Total-return and commodity swaps | Total return of a reference; fixed versus floating commodity price | Usually no exchange | Funding, basis, commodity grade and location [1] |
| CDS and credit indices | Credit protection; a basket of credit risk | No exchange | Credit-event definitions, recovery, index basis [4][6][7] |
| Inflation tools | Fixed inflation versus CPI; TIPS principal linked to CPI | Swaps do not exchange; TIPS link principal | CPI definition, indexation lag, real yields [8][9][10] |
| Structured notes | Debt plus embedded options | Investor pays principal | Issuer credit, linked asset, liquidity [3][11][12] |
| CFDs | Price, level or value difference of an underlying | No exchange; margin only | Leverage, close-out, broker credit [13] |

The table is an entry point, not a substitute for the terms. CDS protection depends on the credit-event definitions; credit indices have rolling series and tranches; inflation swaps and TIPS cover different periods; a structured note's principal protection holds only at maturity and only if the issuer performs. The mechanics and worked examples are in MKT-037's "product family" section [4][6][8][11][13].

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-mkt-020-chain-title fig-mkt-020-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-mkt-020-chain-title">Swaps and Structured Products: three-stage chain</title>
    <desc id="fig-mkt-020-chain-desc">Two parties: Cash flows are exchanged, not principal; Fixed versus floating: Net settlement against one reference rate; Collateral and termination: Margin, credit support and early termination</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Two parties</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Cash flows are exchanged, not principal</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Fixed versus floating</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Net settlement against one reference rate</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Collateral and termination</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Margin, credit support and early termination</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in Swaps and Structured Products — Two parties → Fixed versus floating → Collateral and termination. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Diagram: two legs, netting, risk

<figure id="figure-swap-three-layers">
  <svg role="img" aria-labelledby="fig-swap-layers-title-en fig-swap-layers-desc-en" viewBox="0 0 380 420" width="100%">
    <title id="fig-swap-layers-title-en">An interest-rate swap in three layers: two legs, net settlement and credit risk</title>
    <desc id="fig-swap-layers-desc-en">Layer one computes a 400,000 dollar fixed leg and a 350,000 dollar floating leg on 10 million notional; layer two shows the fixed payer paying 50,000 in year one and receiving 50,000 in year two when floating rises to 4.5 percent; layer three lists counterparty, basis, structured-note and principal-protection conditions.</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Interest-rate swap: two legs, netting, risk</text>
    <text x="20" y="43" font-size="9" fill="var(--muted)" font-family="inherit">Notional $10m | fixed 4.0% | floating 3.5% year 1, 4.5% year 2</text>
    <rect x="16" y="54" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="70" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">① Compute each leg separately</text>
    <text x="28" y="90" font-size="8.6" fill="var(--secondary)" font-family="inherit">Fixed leg: $10m × 4.0% = $400,000</text>
    <text x="28" y="108" font-size="8.6" fill="var(--secondary)" font-family="inherit">Floating leg: $10m × 3.5% = $350,000</text>
    <text x="28" y="128" font-size="8.6" fill="var(--muted)" font-family="inherit">Notional only sizes the interest; principal is usually not exchanged.</text>
    <rect x="16" y="164" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="180" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">② Settle only the net</text>
    <text x="28" y="201" font-size="8.4" fill="var(--secondary)" font-family="inherit">Year 1: $400,000 − $350,000 = +$50,000 (fixed payer pays)</text>
    <text x="28" y="220" font-size="8.4" fill="var(--secondary)" font-family="inherit">Year 2: $400,000 − $450,000 = −$50,000 (fixed payer receives)</text>
    <text x="28" y="241" font-size="8.6" fill="var(--muted)" font-family="inherit">Same contract; a rate move flips who pays whom.</text>
    <rect x="16" y="274" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="290" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">③ Risk is not the notional</text>
    <text x="28" y="311" font-size="8.4" fill="var(--secondary)" font-family="inherit">Counterparty default, collateral and margin calls</text>
    <text x="28" y="329" font-size="8.4" fill="var(--secondary)" font-family="inherit">Floating leg on a different benchmark → basis risk</text>
    <text x="28" y="347" font-size="8.4" fill="var(--secondary)" font-family="inherit">Structured note: issuer credit + linked asset + liquidity</text>
    <text x="28" y="365" font-size="8.4" fill="var(--secondary)" font-family="inherit">Protection needs maturity and issuer performance; not deposit insurance</text>
    <text x="20" y="400" font-size="8.6" fill="var(--muted)" font-family="inherit">Teaching example; fees ignored; both legs assumed to settle net on the same day.</text>
  </svg>
  <figcaption>Figure 2: Three layers. Compute the legs separately: fixed 4.0% is $400,000 and floating 3.5% is $350,000. Settle the net: the fixed payer pays $50,000 in year one and receives $50,000 in year two when floating rises to 4.5%. The risk sits in the counterparty, collateral, benchmark mismatch and note issuer, not in the $10m notional; principal protection is conditional. Teaching figures.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

<!-- kp-supplement:start -->
## Knowledge-point review

### interest-rate basis and cross-currency swaps

**Definition**: Interest-rate swaps exchange fixed and floating interest, basis swaps exchange different floating benchmarks, and cross-currency swaps exchange principal and interest in different currencies.

**Mechanism**: Pricing comes from forward curves, basis, credit and collateral; cross-currency swaps add FX, basis and counterparty risk.

**Example**: For example, a bank uses fixed-for-floating to hedge bond duration and a cross-currency swap to convert dollar debt to yuan.

**Boundary**: Swaps are not risk-free arbitrage; basis, collateral, maturity mismatch and counterparty risk cause losses, and non-standard terms and liquidity limit exit.

### total-return and commodity swaps

**Definition**: A total-return swap exchanges an asset's total return for funding cost, and a commodity swap exchanges a fixed price for a floating commodity price or index return.

**Mechanism**: TRS gives exposure without ownership, commodity swaps lock prices for producers; funding, credit and basis are core risks.

**Example**: For example, a hedge fund uses TRS for equity exposure, and an airline uses a commodity swap to lock fuel cost.

**Boundary**: Swaps are not direct investment; TRS carries counterparty and funding risk, commodity swaps carry basis, liquidity and settlement risk, and OTC terms can hide leverage.

### credit default swaps

**Definition**: A CDS is a credit default swap: the buyer pays a premium and the seller pays on a reference entity's default or credit event.

**Mechanism**: CDS spreads reflect credit and liquidity and support hedging, speculation and capital-structure arbitrage; reference entity, event definitions and settlement determine payouts.

**Example**: For example, an investor buys CDS to hedge bond default, or sells CDS for premium and bears credit risk.

**Boundary**: CDS is not an insurance policy; counterparty, basis, event determination and liquidity risk cause losses, naked CDS selling carries tails, and regulation and clearing matter.

### credit indices

**Definition**: Credit indices track baskets of CDS, such as CDX and iTraxx, grouped by sector and rating.

**Mechanism**: Index spreads reflect broad credit risk and are tradable, tranched and hedgeable; constituents, rolls and liquidity affect prices, and index basis links to single-name CDS.

**Example**: For example, wider investment-grade CDX spreads signal credit concern, and investors buy or sell protection for views.

**Boundary**: A credit index is not single-name credit; constituent changes, rolls, liquidity and basis cause deviations, index hedges do not remove idiosyncratic default, and tranches carry correlation risk.

### inflation instruments

**Definition**: Inflation instruments include inflation-linked bonds, inflation swaps and breakevens for hedging or expressing inflation views.

**Mechanism**: Linkers adjust principal and interest with CPI, real yields reflect real return; swaps exchange fixed for CPI-linked payments, and breakeven is nominal minus real yield.

**Example**: For example, an investor buys TIPS to hedge inflation or receives fixed and pays CPI in a swap.

**Boundary**: Inflation instruments are not perfect hedges; CPI definition, lag, taxes and liquidity create basis, household baskets differ, and extreme inflation or deflation change principal adjustment.

### structured notes

**Definition**: Structured notes are bonds embedding derivatives, with payoffs linked to indices, rates, FX or credit, often with principal protection, caps or autocalls.

**Mechanism**: Payoffs come from option packages, and the issuer hedges or bears risk; protection, participation, barriers and autocalls shape actual return.

**Example**: For example, a principal-protected note offers a floor plus index participation, and an autocall note matures early if the index reaches a trigger.

**Boundary**: Structured notes are not ordinary bonds; terms are complex, liquidity thin, issuer credit and model risk high, maximum returns are often unreachable, and fees and opportunity cost matter.

### CFDs and path dependence

**Definition**: A CFD is a contract for difference exchanging the price change of an underlying without ownership; path dependence means payoff depends on the price path, not just the endpoint.

**Mechanism**: CFDs use margin and financing to lever long and short exposure; path-dependent products such as barriers, autocalls and accumulators change payoff when paths trigger.

**Example**: For example, a CFD on an index pays financing and faces margin calls on adverse moves, and an autocall note terminates if a barrier is touched.

**Boundary**: CFDs are not stocks; counterparty, margin, funding and regulatory risk are high, path-dependent products are model-heavy and illiquid, and historical simulation can underestimate triggers.
### Data and institutional check: interest-rate basis and cross-currency swaps

Before using "interest-rate basis and cross-currency swaps" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns total-return and commodity swaps.

Third, the institutional boundary. credit default swaps and credit indices is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: interest-rate basis and cross-currency swaps

Learning "interest-rate basis and cross-currency swaps" should not stop at a definition. The real exercise is to separate it from "total-return and commodity swaps": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "credit default swaps and credit indices" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of interest-rate basis and cross-currency swaps still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind total-return and commodity swaps reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "interest-rate basis and cross-currency swaps" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "total-return and commodity swaps" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (MKT-M15)

This module registers 7 knowledge points: interest-rate basis and cross-currency swaps; total-return and commodity swaps; credit default swaps; credit indices; inflation instruments; structured notes; CFDs and path dependence. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- interest-rate basis and cross-currency swaps (linked articles: MKT-020, MKT-037): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- total-return and commodity swaps (linked articles: MKT-020, MKT-037): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- credit default swaps (linked articles: MKT-020, MKT-037): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- credit indices (linked articles: MKT-020, MKT-037): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- inflation instruments (linked articles: MKT-020, MKT-037): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- structured notes (linked articles: MKT-020, MKT-037): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- CFDs and path dependence (linked articles: MKT-020, MKT-037): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: CDS vs. Bond Basis: Relative Pricing of Credit Risk (MKT-059), Credit Default Swaps (CDS): Credit Protection, Counterparty Risk and Basis Risk (MKT-086).
- Required prerequisite: Futures Contracts and Margin (MKT-018), Options: Rights, Obligations and Payoffs (MKT-019).
- Related reading: Futures Contracts and Margin (MKT-018), Options: Rights, Obligations and Payoffs (MKT-019).
- Background entry points: [14][15]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Swaps and Structured Products: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Swaps and Structured Products — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Swaps and Structured Products: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Swaps exchange</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">cash flows…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Swaps exchange</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cash flows</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rather than</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">principal,</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">while structured…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">What the product is</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">What the product</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">is: A swap is an…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">What the product</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> is: A swap is</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">an agreement to</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">exchange cash</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">flows over…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Assume a five-yea</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">r interest rate…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Assume a five-ye</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ar interest</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rate swap with</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">$10 million</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">notional, 4.0%…</text>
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
  <figcaption>Figure 3: Swaps and Structured Products — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Swaps and Structured Products: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Swaps and Structured Products: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Spreads, financing,</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">collateral, clearing and</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">taxes.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Instrument | Structure |</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Principal exchange | Main</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">risks | | --- | --- | --- |</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">--- | | Interest rate swap…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Swaps and Structured Products — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Swaps and Structured Products: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Swaps and Structured Products: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Swaps exchange cash</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">flows rather than…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Spreads, financing,</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">collateral, clearing…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Instrument | Structure |</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Principal exchange | Main risks…</text>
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
  <figcaption>Figure 5: Swaps and Structured Products — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Swap netting.** With $10 million notional, 4.0% fixed and 3.5% floating, how much does the fixed-rate payer pay on a net basis?
2. **Direction reversal.** If floating rises to 4.5%, which side pays, and how much?
3. **Structured note.** With $100,000 principal and 50% participation, what is the redemption if the index rises 10%? What if it falls 10% and the note is 100% protected?
4. **Principal protection.** Why can a “100% principal-protected” note still lose principal?
5. **Conditions.** When should this interest-rate swap not be used to manage duration? State one falsifiable condition.
6. **Source check (advanced).** In "Swaps and Structured Products", which claim does registered core source [1] ("Swaps Report Data Dictionary") support? State the claim and give two checks for the source's currency and definition.
7. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Futures Contracts and Margin (MKT-018), Options: Rights, Obligations and Payoffs (MKT-019). Using the core concepts of "Swaps and Structured Products", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
8. **Key-point check.** In "Swaps and Structured Products", what is the definition of the knowledge point "interest-rate basis and cross-currency swaps", and what mechanism does it describe?
9. **Boundary check.** How does "Swaps and Structured Products" describe the boundary of the knowledge point "interest-rate basis and cross-currency swaps"? Give one example or counterexample from the article.
10. **Key-point check.** In "Swaps and Structured Products", what is the definition of the knowledge point "total-return and commodity swaps", and what mechanism does it describe?
11. **Boundary check.** How does "Swaps and Structured Products" describe the boundary of the knowledge point "total-return and commodity swaps"? Give one example or counterexample from the article.

<details>
<summary>Suggested answers</summary>

**1.** 4.0% - 3.5% = 0.5%; 0.5% × 10,000,000 = $50,000, which is the fixed leg of $400,000 netted against the floating leg of $350,000. Annual payment and same-date netting assumed, before fees.

**2.** With floating at 4.5% the floating leg is $450,000, so the floating-rate payer nets 0.5% and pays $50,000; the fixed-rate payer receives $50,000.

**3.** A 10% gain redeems 100,000 + 50% × 10% × 100,000 = $105,000; a fall with protection redeems $100,000, provided the note is held to maturity and the issuer performs. Hypothetical.

**4.** Protection depends on holding to maturity and performance by the issuer (and guarantor); an early sale, issuer default or participation terms can leave the investor with less than principal.

**5.** It should not be used when counterparty credit costs rise or when the floating leg is not tied to the same rate benchmark as the exposure being managed; a falsifiable condition, for example, is a floating leg whose repricing benchmark differs from that of the balance sheet, or margin calls whose carrying cost exceeds the duration benefit.

**6.** Reference answer: source [1] is U.S. Commodity Futures Trading Commission, "Swaps Report Data Dictionary" (https://www.cftc.gov/MarketReports/SwapsReports/DataDictionary/index.htm, accessed 2026-11-05), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**7.** Reference answer: Required prerequisite: Futures Contracts and Margin (MKT-018), Options: Rights, Obligations and Payoffs (MKT-019). In light of the article's core idea: Example: For example, a bank uses fixed-for-floating to hedge bond duration and a cross-currency swap to convert dollar debt to yuan. Also state the boundary or counterexample: Example: For example, a bank uses fixed-for-floating to hedge bond duration and a cross-currency swap to convert dollar debt to yuan. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**8.** Reference answer — Definition: Interest-rate swaps exchange fixed and floating interest, basis swaps exchange different floating benchmarks, and cross-currency swaps exchange principal and interest in different currencies. Mechanism: Pricing comes from forward curves, basis, credit and collateral; cross-currency swaps add FX, basis and counterparty risk.

**9.** Reference answer — Boundary: Swaps are not risk-free arbitrage; basis, collateral, maturity mismatch and counterparty risk cause losses, and non-standard terms and liquidity limit exit. Example: For example, a bank uses fixed-for-floating to hedge bond duration and a cross-currency swap to convert dollar debt to yuan.

**10.** Reference answer — Definition: A total-return swap exchanges an asset's total return for funding cost, and a commodity swap exchanges a fixed price for a floating commodity price or index return. Mechanism: TRS gives exposure without ownership, commodity swaps lock prices for producers; funding, credit and basis are core risks.

**11.** Reference answer — Boundary: Swaps are not direct investment; TRS carries counterparty and funding risk, commodity swaps carry basis, liquidity and settlement risk, and OTC terms can hide leverage. Example: For example, a hedge fund uses TRS for equity exposure, and an airline uses a commodity swap to lock fuel cost.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-020-01"></div>

<div data-photo="PH-MKT-020-02"></div>

<div data-photo="PH-MKT-020-03"></div>

<div data-photo="PH-MKT-020-04"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Commodity Futures Trading Commission | Interest rate swaps are primarily based on one or more reference rates, such as swaps of payments determined by fixed and floating rates; an FX swap exchanges two currencies at a fixed rate on one date and reverses the exchange on a later date. Coverage note (page re-fetched 2026-11-05, HTTP 200, 87,518 bytes, cached at docs/data-evidence/m020-cftc-swapsdd.htm): in the tag-stripped text margin occurs 3 times and collateral 5 times, while initial, variation and netting each occur 0 times, so this page does not define initial or variation margin for cleared swaps or close-out netting; the article does not attribute those mechanics to it. The same page also lists total-return swaps and other commodity categories, including commodity swaps, used for the product-family table. |
| [2] Bank for International Settlements | At end-June 2025, global OTC derivatives notional outstanding was $846 trillion and gross market value was $21.8 trillion; interest rate derivatives were about 79% of notional, and FX derivatives notional was $155 trillion. Scope note (page re-fetched 2026-11-05, HTTP 200, 137,269 bytes, cached at docs/data-evidence/m020-bis-otc.htm): the page reports gross market value (the phrase occurs 9 times) but its text layer contains no statement about netting agreements or collateral (0 hits each), so this article quotes only the reported figures and does not characterise whether gross market value is measured before or after netting or collateral. |
| [3] U.S. Securities and Exchange Commission (EDGAR) | The structured notes are unsecured senior notes issued by BofA Finance LLC and guaranteed by Bank of America Corporation; payments are subject to the credit risk of the issuer and guarantor, the return is linked to the performance of underlying equities or ADRs, the amount at maturity may be less than, equal to or greater than principal, and the notes are generally not listed on a securities exchange. Coverage note (2026-11-05): this filing states that the amount payable at maturity may be less than, equal to or greater than principal, which is the basis for the article's three-way protection wording; it does not use the term embedded leverage, so the article labels that term as its own. |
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
| [14] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [15] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [16] World Bank | The World Bank World Development Indicators series “Net financial flows, IBRD (NFL, current US$)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [17] World Bank | The World Bank Open Data indicator “Realization of national assessments (yes=1, no=0, see notes if available)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [18] World Bank | The World Bank Open Data indicator “Administration of oral reading fluency tests (yes=1, no=0, see notes if available)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [19] World Bank | The World Bank Open Data indicator “Binding coverage, manufactured products (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [20] World Bank | The World Bank Open Data indicator “Tariff rate, applied, weighted mean, manufactured products (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Commodity Futures Trading Commission. “Swaps Report Data Dictionary.” <https://www.cftc.gov/MarketReports/SwapsReports/DataDictionary/index.htm> (accessed 2026-11-05)
2. Bank for International Settlements. “OTC derivatives statistics at end-June 2025.” <https://www.bis.org/publ/otc_hy2512.htm> (accessed 2026-11-05)
3. BofA Finance LLC; Bank of America Corporation. “Notes Linked to One or More Common Equity Securities (424B2 product supplement).” U.S. Securities and Exchange Commission, EDGAR. <https://www.sec.gov/Archives/edgar/data/1682472/000119312522315468/d427660d424b2.htm> (accessed 2026-10-30)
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
14. U.S. Commodity Futures Trading Commission. “Commitments of Traders reports.” <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)

15. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
16. World Bank. *Net financial flows, IBRD (NFL, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.NFL.MIBR.CD> (accessed 2026-12-19)
17. World Bank. *Realization of national assessments (yes=1, no=0, see notes if available) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3_NATIONAL.ASSESSMENTS> (accessed 2026-12-19)
18. World Bank. *Administration of oral reading fluency tests (yes=1, no=0, see notes if available) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.4_ORAL.READING.TEST> (accessed 2026-12-19)
19. World Bank. *Binding coverage, manufactured products (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.TAX.MANF.BC.ZS> (accessed 2026-12-19)
20. World Bank. *Tariff rate, applied, weighted mean, manufactured products (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.TAX.MANF.WM.AR.ZS> (accessed 2026-12-19)
