---
lang: en
title: FX Quotes and Trading Instruments
slug: fx-quotes-and-trading-instruments
summary: FX is quoted in currency pairs; spot, forward, swap, futures and option instruments carry different rights, cash flows, margin and counterparty risks.
---


## What the product is

A foreign exchange trade converts one currency into another, and rates are quoted in currency pairs: in the illustrative quote EUR/USD = 1.1000, one euro buys 1.1000 U.S. dollars, so the first currency is the base currency and the second the quote currency. “Base currency” here is the quoting convention for a pair, not the monetary base that FIN-005 describes on a central bank's balance sheet, and the rate is illustrative rather than a live quote: it is an integer chosen for mental arithmetic, whereas the registered EUR_USD monthly series on this site records 1.1513 for September 2026 (published on this site's CHART-007 page); the two are different things. Spot, forward, FX swap, currency swap, futures and options are all FX instruments, but their legal structures differ. The BIS April 2025 survey put average OTC FX turnover at about $9.6 trillion per day; spot was about 31%, outright forwards about 19%, FX swaps about 42%, currency swaps about 2% and options about 7% (shares are rounded and sum to slightly over 100%) [2].

## Rights, obligations and cash flows

| Instrument | What the buyer or holder obtains | Cash flow and margin | Main counterparty |
| --- | --- | --- | --- |
| Spot | Currency exchanged at the traded rate | Full payment; typically T+2 | Bank, market maker |
| Forward | Future delivery at an agreed rate | Full delivery; collateral may apply | OTC counterparty |
| FX swap | A near leg and an opposite far leg | Principal exchanged twice; funding and roll | Bank, corporate |
| FX futures | Standardized contract under exchange rules | Initial margin, daily mark-to-market, margin calls | Exchange and clearinghouse |
| FX option | Right to buy or sell at a strike | Buyer pays premium; writer owes performance | Exchange or OTC counterparty |

The table sets out the same arrangements as flows over time; the amount column uses expressions or document terms, not market data:

| Time or condition | Cash flow | Amount | Currency | Uncertainty |
| --- | --- | --- | --- | --- |
| Deal spot | Exchange the two currencies at the agreed rate | Notional × spot rate | Base and quote currency | Settlement is normally T+2, so the rate moves in between; both legs are obligations |
| Sign a forward | Exchange at the contracted rate on the maturity date | Notional × forward rate | Base and quote currency | Counterparty credit, margin or credit-line terms; performance is due at maturity |
| Enter an FX swap | Swap principal near and far in opposite directions | Two principal exchanges (near spot, far forward) | Both currencies | The roll cost is set by the rate differential; each leg carries counterparty risk |
| Buy an FX option | Pay premium for the right to exchange at the strike | Premium; on exercise exchange at the strike | Quote currency | Maximum loss is the premium; the option can expire worthless |
| Sell an FX option | Receive premium and take the obligation | Premium received; exchange at the strike if assigned | Quote currency | Uncovered loss can far exceed the premium |
| Exchange-traded FX futures | Post margin and mark to market daily | Notional × margin rate; profit or loss = rate change × multiplier | Contract settlement currency | Margin calls and liquidation; the rules differ from OTC forwards |

One ICE US Dollar Index futures contract is $1,000 times the index[3]. A 0.010 index-point move equals $10 and the minimum tick of 0.005 equals $5. Contract months are March, June, September and December, and trading ceases at 10:16 Eastern time two days before settlement. The index is not a single currency pair.

## Quotes, spreads and participants

For most pairs one pip is 0.0001; for pairs quoted to two decimals, such as yen quotes, it is 0.01. The bid-offer difference is the spread; retail quotes may add commissions or mark-ups. Participants include banks, market makers, corporates, funds, brokers, exchanges and clearinghouses. Interdealer trading is mainly OTC; futures and options trade on exchanges.

The two ways of quoting the same pair are reciprocals: the illustrative quote EUR/USD = 1.1000 says one euro buys 1.1000 US dollars; read as “how many euros per US dollar” it is 1 ÷ 1.1000 ≈ 0.9091 euros. Which of the two counts as the direct quote and which as the indirect one depends on which currency you treat as home: the same number is a direct quote for a dollar-based reader and an indirect quote for a euro-based reader (this framing is the article's own convention). Taking the reciprocal changes only how the price is presented; it changes neither the spread, the costs or the counterparty structure, and it cannot tell you which side is cheaper.

## Trading, holding and exit

Spot settles in full on the settlement date. A forward can be delivered, closed early or rolled. A swap funds and rolls a position through its near and far legs. Futures are usually closed or rolled, or delivered under exchange rules. Options can be closed, exercised or left to expire. Retail FX often uses rolling settlement and overnight financing; terms vary by broker and jurisdiction. The T+2 spot settlement, the roll and the overnight interest are this article's description of market convention: none of the three registered sources states them (the CFTC page covers risk and margin, the BIS page turnover and instrument shares, the ICE page only that contract's own last trading day and settlement), so settlement dates and financing terms follow the account agreement and the exchange rules.

## Costs and risks

Costs include spreads, commissions, overnight interest, margin funding and taxes. Risks include adverse currency moves, leverage, liquidity, settlement timing, counterparty default, regulation and cross-border capital restrictions. The CFTC warns that margin trading can make an investor responsible for losses exceeding the amount deposited, and that the forex market is volatile and risky [1]. Futures are marked to market daily and may trigger margin calls; OTC forwards and swaps depend on the counterparty and collateral.

## Terms and documents

OTC transactions use a master agreement and a confirmation that set out the settlement date, exchange rate, notional principal, collateral and termination terms; futures and options follow exchange contract specifications, margin and clearing rules. For retail accounts, check registration and customer-fund segregation.

## Comparison and boundaries

| Instrument | Legal claim | Cash flow | Main risks |
| --- | --- | --- | --- |
| Spot | Immediate exchange | Full payment | Settlement, liquidity |
| Forward | Contractual exchange at maturity | Delivery at maturity | Counterparty, credit |
| Futures | Standardized rights and obligations | Margin, mark-to-market | Leverage, margin calls, basis |
| Option | Buyer's right, writer's obligation | Premium, exercise | Buyer loses at most the premium; an uncovered writer can lose far more than the premium received |

FX futures are standardized and centrally cleared; retail FX is mostly OTC and depends on the counterparty. The dollar index is not a single exchange rate.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-fx-quotes-and-trading-instruments-title fig-fx-quotes-and-trading-instruments-desc" viewBox="0 0 470 323" width="100%">
<title id="fig-fx-quotes-and-trading-instruments-title">FX Quotes and Trading Instruments: concept comparison</title>
<desc id="fig-fx-quotes-and-trading-instruments-desc">Spot: Immediate delivery; Full principal; Settlement and counterparty risk | Forward: Future delivery agreed now; Locks price; carries credit exposure; Counterparty and liquidity risk | Option: Premium buys a right; The buyer has no obligation; Premium, volatility and margin risk</desc>
<rect x="0.5" y="0.5" width="469" height="322" rx="12" fill="var(--surface)" stroke="var(--border)"/>
      <rect x="20" y="18" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="38" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">Spot</text>
      <circle cx="32" cy="51" r="2.4" fill="var(--accent)"/><text x="42" y="54" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Immediate delivery</tspan></text><circle cx="32" cy="66" r="2.4" fill="var(--accent)"/><text x="42" y="69" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Full principal</tspan></text><circle cx="32" cy="81" r="2.4" fill="var(--accent)"/><text x="42" y="84" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Settlement and counterparty risk</tspan></text>
      <rect x="20" y="117" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="137" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">Forward</text>
      <circle cx="32" cy="150" r="2.4" fill="var(--accent)"/><text x="42" y="153" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Future delivery agreed now</tspan></text><circle cx="32" cy="165" r="2.4" fill="var(--accent)"/><text x="42" y="168" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Locks price; carries credit exposure</tspan></text><circle cx="32" cy="180" r="2.4" fill="var(--accent)"/><text x="42" y="183" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Counterparty and liquidity risk</tspan></text>
      <rect x="20" y="216" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="236" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">Option</text>
      <circle cx="32" cy="249" r="2.4" fill="var(--accent)"/><text x="42" y="252" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Premium buys a right</tspan></text><circle cx="32" cy="264" r="2.4" fill="var(--accent)"/><text x="42" y="267" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">The buyer has no obligation</tspan></text><circle cx="32" cy="279" r="2.4" fill="var(--accent)"/><text x="42" y="282" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Premium, volatility and margin risk</tspan></text>
</svg>
  <figcaption>Figure 1: Spot, forward and option features in “FX Quotes and Trading Instruments”. The diagram is conceptual; the documents cited in the article govern the details.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Diagram: what 100 pips cost in margin

<figure id="figure-fx-pnl-chain">
  <svg role="img" aria-labelledby="fig-fx-pnl-title-en fig-fx-pnl-desc-en" viewBox="0 0 380 320" width="100%">
    <title id="fig-fx-pnl-title-en">What a 100-pip EUR/USD fall does to margin</title>
    <desc id="fig-fx-pnl-desc-en">EUR/USD falls from 1.1000 to 1.0900, or 100 pips. Buying EUR 100,000 gives USD 110,000 notional; one pip is USD 10 and 100 pips lose USD 1,000. Margin at 5% is USD 5,500, so the loss is 18.2% of margin.</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">100 pips, how much margin</text>
    <text x="20" y="43" font-size="9.5" fill="var(--muted)" font-family="inherit">EUR/USD 1.1000 | buy EUR 100,000 | margin 5%</text>
    <text x="60" y="58" font-size="9.2" fill="var(--muted)" font-family="inherit">Exit 1.0900</text>
    <text x="340" y="58" font-size="9.2" fill="var(--muted)" text-anchor="end" font-family="inherit">Entry 1.1000</text>
    <line x1="60" y1="72" x2="340" y2="72" stroke="var(--gold)" stroke-width="1.2"/>
    <path d="M60 72 L67 68 M60 72 L67 76" fill="none" stroke="var(--gold)" stroke-width="1.2"/>
    <path d="M340 72 L333 68 M340 72 L333 76" fill="none" stroke="var(--gold)" stroke-width="1.2"/>
    <circle cx="60" cy="72" r="3" fill="var(--down)"/>
    <circle cx="340" cy="72" r="3" fill="var(--accent)"/>
    <text x="190" y="94" font-size="9.2" fill="var(--gold)" text-anchor="middle" font-family="inherit">−0.0100 = 100 pips</text>
    <line x1="40" y1="112" x2="340" y2="112" stroke="var(--border)" stroke-width="1.2"/>
    <line x1="60" y1="64" x2="60" y2="112" stroke="var(--down)" stroke-width="1" stroke-dasharray="3 3"/>
    <line x1="340" y1="64" x2="340" y2="112" stroke="var(--accent)" stroke-width="1" stroke-dasharray="3 3"/>
    <g fill="var(--muted)" font-size="8.8" text-anchor="middle" font-family="inherit">
      <text x="60" y="130">1.0900</text>
      <text x="115" y="130">1.0925</text>
      <text x="190" y="130">1.0950</text>
      <text x="265" y="130">1.0975</text>
      <text x="340" y="130">1.1000</text>
    </g>
    <rect x="40" y="165" width="300" height="22" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="165" width="54.5" height="22" fill="var(--down)" opacity="0.62"/>
    <text x="40" y="157" font-size="9.2" fill="var(--muted)" font-family="inherit">Margin USD 5,500</text>
    <text x="340" y="157" font-size="9.2" fill="var(--muted)" text-anchor="end" font-family="inherit">Loss USD 1,000 (18.2%)</text>
    <line x1="94.5" y1="160" x2="94.5" y2="192" stroke="var(--text)" stroke-width="1" stroke-dasharray="2 3"/>
    <text x="100" y="181" font-size="8.8" fill="var(--down)" font-family="inherit">18.2%</text>
    <text x="20" y="238" font-size="9.2" fill="var(--muted)" font-family="inherit">1 pip = 0.0001 → USD 10 on EUR 100,000</text>
    <text x="20" y="258" font-size="9.2" fill="var(--muted)" font-family="inherit">100 pips → USD 1,000; margin = 110,000 × 5% = USD 5,500</text>
    <text x="20" y="282" font-size="9" fill="var(--muted)" font-family="inherit">Spread, commission and overnight interest excluded; quote is a teaching example.</text>
  </svg>
  <figcaption>Figure 2: A fall from 1.1000 to 1.0900 is 100 pips. EUR 100,000 has USD 110,000 notional; one pip is USD 10 and 100 pips lose USD 1,000. Margin at 5% is USD 5,500, so the loss is about 18.2% of margin. Teaching quote, fees excluded.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

<!-- kp-supplement:start -->
## Knowledge-point review

### spot FX

**Definition**: Spot FX exchanges currencies for settlement within about two business days at the spot rate.

**Mechanism**: Spot rates reflect rate differentials, trade, capital flows and expectations; quotes have bid, ask and mid rates.

**Example**: For example, a firm converts dollars to yuan today at the spot rate for settlement in two business days.

**Boundary**: Spot is not instant cash; settlement timing, settlement risk and liquidity affect cost, and spreads widen under stress.

### cross rates

**Definition**: A cross rate prices two non-dollar currencies directly, usually derived from their dollar rates.

**Mechanism**: Cross rates should satisfy triangular arbitrage; spreads, liquidity and convention determine whether a direct cross is usable.

**Example**: For example, euro-yen can be computed from euro-dollar and dollar-yen, and deviations trigger triangular arbitrage.

**Boundary**: A cross rate is not independent; dollar liquidity and currency spreads affect the synthetic rate, and a direct cross may be costlier or thinner.

### FX forwards

**Definition**: An FX forward fixes an exchange rate for a future date to hedge currency risk.

**Mechanism**: Forward rates reflect spot and rate differentials near interest-rate parity; deliverable and non-deliverable, tenor and counterparty credit differ.

**Example**: For example, an exporter locks the yuan rate on dollar receipts six months ahead to avoid depreciation losses.

**Boundary**: A forward is not free insurance; it forgoes favourable moves, forward points reflect differentials but carry basis and credit risk, and counterparty default matters.

### non-deliverable forwards

**Definition**: An NDF is a non-deliverable FX forward settled in cash for the difference between the contracted and fixing rates.

**Mechanism**: NDFs are common for restricted or non-convertible currencies, with quotes reflecting offshore expectations, rate differentials and control risk.

**Example**: For example, a firm hedges yuan with a dollar-settled NDF and pays only the difference at maturity without delivering yuan.

**Boundary**: NDFs are not spot substitutes; fixing, settlement currency, controls and counterparty risk create basis, and liquidity may concentrate in a few tenors.

### FX swaps

**Definition**: An FX swap buys one currency spot and sells it forward, or the reverse, economically short-term FX funding.

**Mechanism**: Swap points reflect rate differentials and tenor and are used to roll dollar liquidity, manage cash and arbitrage; both legs execute together.

**Example**: For example, a bank buys dollars spot and sells them one month forward, lending yuan for temporary dollars.

**Boundary**: A swap is not an outright forward; it fixes both legs, basis, collateral and rollover risk affect cost, and it cannot alone hedge a long-term exposure.

### cross-currency swaps

**Definition**: A cross-currency swap exchanges principal and interest streams in different currencies over a longer term, used for balance-sheet and cross-border funding hedges.

**Mechanism**: It includes principal exchange and two interest legs, with basis reflecting funding supply and demand; counterparty and collateral risk matter.

**Example**: For example, a firm issues dollar debt, swaps into yuan and fixes interest, then swaps back at maturity.

**Boundary**: A cross-currency swap is not a simple forward; principal, interest and basis are complex, and early termination, credit and regulatory capital affect cost.

### FX futures and options

**Definition**: FX futures are exchange-traded standardised future currency contracts, and FX options are rights to buy or sell currency.

**Mechanism**: Futures carry margin, daily marking and delivery, while options carry premium, volatility and time decay; exchange clearing reduces counterparty risk.

**Example**: For example, an exporter buys dollar puts to protect against depreciation and loses only the premium if the dollar rises.

**Boundary**: Futures and options are not universal hedges; basis, margin calls, liquidity and option mispricing cause losses, and standard contracts may not match cash flows.

### onshore, offshore and delivery

**Definition**: The onshore market operates under local regulation and settlement, while the offshore market trades the same currency abroad; delivery exchanges currency or settles cash.

**Mechanism**: Onshore and offshore rates can diverge due to controls, liquidity and participants; deliverable and non-deliverable contracts differ.

**Example**: For example, CNH and CNY can gap during controls or risk events, forcing firms to choose a deliverable channel.

**Boundary**: Onshore and offshore are not one market; arbitrage is constrained by rules and settlement, and delivery location, law and time zones create risk that can keep gaps open.
### Data and institutional check: FX quotes

Before using "FX quotes" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns spot and forward.

Third, the institutional boundary. FX futures is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: FX quotes

Learning "FX quotes" should not stop at a definition. The real exercise is to separate it from "spot and forward": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "FX futures" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of FX quotes still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind spot and forward reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "FX quotes" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "spot and forward" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (MKT-M12)

This module registers 8 knowledge points: spot FX; cross rates; FX forwards; non-deliverable forwards; FX swaps; cross-currency swaps; FX futures and options; onshore, offshore and delivery. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- spot FX (linked articles: MKT-017, MKT-033): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- cross rates (linked articles: MKT-017, MKT-033): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- FX forwards (linked articles: MKT-017, MKT-033): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- non-deliverable forwards (linked articles: MKT-017, MKT-033): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- FX swaps (linked articles: MKT-017, MKT-033): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- cross-currency swaps (linked articles: MKT-017, MKT-033): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- FX futures and options (linked articles: MKT-017, MKT-033): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- onshore, offshore and delivery (linked articles: MKT-017, MKT-033): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Purchasing Power Parity, Real Exchange Rates and Carry Trades: Three Tests and Failure Conditions (MKT-079), FX Options and the Volatility Smile: Strikes, Skew and Tail Risk (MKT-081), FX Carry, Hedging Costs and Deviations from Interest Parity (MKT-100).
- Required prerequisite: Assets and Instruments (MKT-001).
- Related reading: Assets and Instruments (MKT-001), Futures Contracts and Margin (MKT-018).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">FX Quotes and Trading Instruments: mechanism chain</title>
    <desc id="fig-batch-chain-desc">FX Quotes and Trading Instruments — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">FX Quotes and Trading Instruments: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">FX is quoted in</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">currency pairs…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">FX is quoted in</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">currency pairs;</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">spot, forward,</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">swap, futures</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and option…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">What the product is</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">What the product</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">is: A foreign…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">What the product</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> is: A foreign</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">exchange trade</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">converts one</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">currency into…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Costs and risks</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Costs include</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">spreads, commissi…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Costs include</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">spreads, commiss</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ions, overnight</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">interest,</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">margin funding…</text>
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
  <figcaption>Figure 3: FX Quotes and Trading Instruments — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">FX Quotes and Trading Instruments: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">FX Quotes and Trading Instruments: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Costs include spreads,</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">commissions, overnight</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">interest, margin funding</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and taxes.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Instrument | Legal claim</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Cash flow | Main risks |</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | --- | --- | --- | |</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Spot | Immediate exchange |…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: FX Quotes and Trading Instruments — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">FX Quotes and Trading Instruments: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">FX Quotes and Trading Instruments: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">FX is quoted in</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">currency pairs…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Costs include</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">spreads, commissions…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Instrument | Legal claim |</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Cash flow | Main risks | | ---…</text>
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
  <figcaption>Figure 5: FX Quotes and Trading Instruments — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-mkt-017-fx-6-en-t wbf-mkt-017-fx-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-mkt-017-fx-6-en-t">Official exchange rate (LCU per USD, period average): five countries (2000–2025)</title>
<desc id="wbf-mkt-017-fx-6-en-d">World Bank official exchange rate, annual period average (local currency units per US dollar); complete annual observations for five countries from 2000 to 2025 (26 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,214.6 57.2,214.6 72.4,214.6 87.6,214.6 102.8,214.6 118.0,214.6 133.2,214.6 148.4,214.6 163.6,214.7 178.8,214.7 194.0,214.7 209.2,214.8 224.4,214.8 239.6,214.8 254.8,214.8 270.0,214.8 285.2,214.8 300.4,214.7 315.6,214.8 330.8,214.7 346.0,214.7 361.2,214.8 376.4,214.7 391.6,214.7 406.8,214.7 422.0,214.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,203.5 57.2,201.9 72.4,201.5 87.6,202.6 102.8,203.4 118.0,203.2 133.2,202.5 148.4,202.4 163.6,204.0 178.8,205.1 194.0,205.7 209.2,206.6 224.4,206.6 239.6,204.6 254.8,203.7 270.0,202.0 285.2,203.4 300.4,203.0 315.6,203.2 330.8,203.3 346.0,203.6 361.2,203.2 376.4,200.8 391.6,199.8 406.8,198.6 422.0,198.8"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,210.5 57.2,210.2 72.4,210.1 87.6,210.3 102.8,210.4 118.0,210.6 133.2,210.4 148.4,210.9 163.6,210.6 178.8,210.1 194.0,210.4 209.2,210.3 224.4,209.5 239.6,209.0 254.8,208.7 270.0,208.3 285.2,208.0 300.4,208.2 315.6,207.9 330.8,207.6 346.0,207.2 361.2,207.2 376.4,206.7 391.6,206.3 406.8,206.2 422.0,205.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,89.3 57.2,71.4 72.4,75.8 87.6,82.5 102.8,87.5 118.0,101.1 133.2,108.8 148.4,111.7 163.6,92.7 178.8,72.9 194.0,86.4 209.2,91.8 224.4,89.7 239.6,93.2 254.8,98.0 270.0,89.2 285.2,85.9 300.4,89.2 315.6,92.7 330.8,85.4 346.0,83.7 361.2,87.8 376.4,71.3 391.6,69.7 406.8,63.3 422.0,56.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 57.2,215.2 72.4,215.2 87.6,215.2 102.8,215.2 118.0,215.2 133.2,215.3 148.4,215.3 163.6,215.3 178.8,215.3 194.0,215.3 209.2,215.3 224.4,215.3 239.6,215.3 254.8,215.2 270.0,215.1 285.2,215.1 300.4,215.1 315.6,215.1 330.8,215.1 346.0,214.9 361.2,214.9 376.4,214.9 391.6,214.9 406.8,214.9 422.0,214.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">1536 LCU per USD</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-112.0 LCU per USD</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">Japan</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">India</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">South Korea</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Brazil</text>
</svg>
  <figcaption>Figure 6: Official exchange rate (LCU per USD, period average): five countries (2000–2025). Unit: LCU per USD; sample: 5 countries, complete annual series from 2000 to 2025, 26 annual observations (China, Japan, India, South Korea, Brazil); Source: World Bank Open Data (PA.NUS.FCRF), see source [11]; reproducible data table: docs/data-verification/wb-mkt-017-fx.csv.</figcaption>
</figure>

## Exercises

1. **Notional value.** If you buy EUR 100,000 at EUR/USD = 1.1000, what is the dollar notional?
2. **Pip value.** What is a one-pip (0.0001) move worth? What about 50 pips?
3. **Leverage.** At a 5% margin requirement, how much margin is needed, and what is the loss and margin percentage if the rate falls 100 pips?
4. In 100 words, state the core metric in "FX Quotes and Trading Instruments", including its denominator and unit.
5. Write "FX quotes" and "spot and forward" as observable variables and name the time gap between them.
6. Find one rule change in "FX futures" and explain how it changes sample coverage.
7. In "FX Quotes and Trading Instruments": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "FX Quotes and Trading Instruments": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "FX Quotes and Trading Instruments": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
11. **Source check.** Return to source [1], Fraud Advisory: Foreign Currency (Forex) Fraud, and locate one checkable fact about "FX quotes" used in "FX Quotes and Trading Instruments". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
12. **Source check (advanced).** In "FX Quotes and Trading Instruments", which claim does registered core source [1] ("Fraud Advisory: Foreign Currency (Forex) Fraud") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Assets and Instruments (MKT-001). Using the core concepts of "FX Quotes and Trading Instruments", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** 100,000 × 1.1000 = $110,000. Hypothetical, excluding fees.

**2.** 100,000 × 0.0001 = $10; 50 pips = $500.

**3.** Margin is 110,000 × 5% = $5,500; the loss is $1,000, or about 18.2% of margin. Hypothetical, excluding spread, commission and overnight interest.

**12.** Reference answer: source [1] is U.S. Commodity Futures Trading Commission, "Fraud Advisory: Foreign Currency (Forex) Fraud" (https://www.cftc.gov/LearnAndProtect/FraudAwarenessPrevention/CFTCFraudAdvisories/fraudadv_forex, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Assets and Instruments (MKT-001). In light of the article's core idea: Example: For example, a firm converts dollars to yuan today at the spot rate for settlement in two business days. Also state the boundary or counterexample: Example: For example, a firm converts dollars to yuan today at the spot rate for settlement in two business days. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-017-01"></div>

<div data-photo="PH-MKT-017-02"></div>

<div data-photo="PH-MKT-017-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Commodity Futures Trading Commission | The forex market is volatile and carries substantial risks, and margin trading can make an investor responsible for losses that greatly exceed the amount deposited. |
| [2] Bank for International Settlements | OTC FX turnover averaged about $9.6 trillion per day in April 2025, with spot at about 31%, outright forwards 19%, FX swaps 42%, currency swaps about 2% and options 7% (rounded). |
| [3] ICE Futures U.S. | One ICE US Dollar Index futures contract is $1,000 times the index; a 0.010 index point move equals $10 and the minimum tick of 0.005 equals $5; contract months are March, June, September and December; trading ceases at 10:16 Eastern time two days before settlement; settlement is physical against six component currencies. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, WFP to Laos (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Italy to Mozambique (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, USAID to Malawi (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Luxembourg to Niger (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | Used to show long-run local-currency paths against the dollar; currency units differ in scale, so the chart compares each currency’s movement against the dollar rather than absolute levels. |

## Sources

1. U.S. Commodity Futures Trading Commission. “Fraud Advisory: Foreign Currency (Forex) Fraud.” <https://www.cftc.gov/LearnAndProtect/FraudAwarenessPrevention/CFTCFraudAdvisories/fraudadv_forex> (accessed 2026-10-30)
2. Bank for International Settlements. “OTC foreign exchange turnover in April 2025.” <https://www.bis.org/statistics/rpfx25_fx.htm> (accessed 2026-10-30)
3. Intercontinental Exchange. “US Dollar Index Futures.” <https://www.ice.com/products/194/US-Dollar-Index-Futures> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. *SEC market regulation*. SEC. <https://www.sec.gov/> (accessed 2026-11-25)
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
7. World Bank. *International aid disbursed to total education, WFP to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.9_LAO.TOTA.AID.WFP> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, Italy to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.9_MOZ.TOTA.AID.ITA> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, USAID to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.9_MWI.TOTA.AID.USAID> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, Luxembourg to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.9_NER.TOTA.AID.LUX> (accessed 2026-12-19)
11. World Bank. *World Bank Open Data indicator PA.NUS.FCRF: PA.NUS.FCRF*. World Bank. <https://data.worldbank.org/indicator/PA.NUS.FCRF> (accessed 2026-12-21)
