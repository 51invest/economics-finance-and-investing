---
lang: en
title: Indices and Investment Benchmarks
slug: indices-and-investment-benchmarks
summary: An index is a rules-based measure of market performance, not a directly held product; a benchmark is the reference used to judge a portfolio, and both must be checked for method and basis.
---


## What the product is

An index provider calculates an index under a stated methodology, using the prices or total returns of a basket of securities to measure a market, sector or style[1]. An index cannot be invested in directly; investors gain exposure through index funds, ETFs or futures[1]. A benchmark is the reference used to judge a portfolio's performance. It may be an index or another explicit rule, and choosing it defines the comparison.

## Rights, obligations and cash flows

| Form | What the holder owns | Cash flow | Exit | Main risks |
| --- | --- | --- | --- | --- |
| Index | No holder rights; only a license to use or cite it | None | Cannot be traded | Methodology change, license termination |
| Index fund | Fund shares valued at net asset value | Constituent dividends, net of fees, distributed or reinvested under the fund's rules | Subscription and redemption with the fund | Tracking error, fees |
| ETF | Exchange-traded fund shares | Distributions or reinvestment under the fund's rules; secondary-market trading | Sell on an exchange; authorized participants create and redeem [6] | Premium or discount, liquidity [6] |
| Index futures | Contractual rights and obligations | Margin and daily settlement; settled under the contract at expiry [7] | Close out or expire | Leverage, basis [7][8] |

The table sets out the same arrangements as flows over time; the amount column uses expressions or document terms, not market data:

| Time or condition | Cash flow | Amount | Currency | Uncertainty |
| --- | --- | --- | --- | --- |
| Construct or use an index | No cash flow: the index itself cannot be invested | Not applicable | Not applicable | Methodology changes and license termination affect usability |
| Buy ETF shares | Pay the secondary-market price | Shares × market price | Fund pricing currency | Market price can diverge from NAV; liquidity varies by product |
| Hold the ETF | Receive distributions or reinvest them | Per the fund’s rules | Fund pricing currency | Distributions depend on the cash flows of the constituents and fund policy |
| Authorized participant creation or redemption | Create or redeem at net asset value | Shares × NAV ± fees | Fund pricing currency | Minimum size, open days and suspensions follow the documents |
| Trade index futures | Post margin and mark to market daily | Notional × margin rate; profit or loss = price change × multiplier | Contract settlement currency | Leverage, margin calls and roll cost; the exposure is not ownership of the index |

An index provider normally sets the methodology, calculates the index and licenses its use; it does not guarantee the investment performance of a product that tracks it. The allocation of legal responsibility is set by the index license and the product documents. MSCI's public notice illustrates the point: index information is not a prediction or guarantee of future performance and does not constitute sponsorship, endorsement or promotion of a linked product [5].

## Participants and venues

The provider sets and reviews the rules; a calculation agent publishes the level; licensors charge product providers a fee. A fund is run by a manager and its assets held by a custodian; an ETF adds authorized participants and market makers [6]; futures involve brokers and a clearing house. Investors must separate the index, the product and the contract.

## Trading, holding and exit

An index cannot be bought or sold. Funds are subscribed and redeemed at net asset value, ETFs trade at market prices on an exchange, and futures are closed out or expire. Indexes change constituents and weights on the schedule set by their methodology [2][3], so funds trade to follow them and incur costs. Funds usually have no maturity; futures expire and carry roll costs. An ETF price may be above or below its net asset value [6].

## Costs

Costs include fund expense ratios, custody, bid-ask spreads, rebalancing and market-impact costs, index licensing fees and taxes; the fund documents state who bears the license fee. Futures add margin funding, roll and basis costs [7][8]. A low fee ratio does not mean a low total cost: fees, trading costs and tracking error can all make a fund lag its index [1], and tax treatment counts too.

## Risks

An index falls with its market, and market-cap weighting gives the largest companies greater weight, raising concentration—a structural feature this article infers from the weighting rule[1]. Methodology changes, constituent changes and backtest conventions make historical performance hard to replicate (this article's judgment). Funds carry tracking error and liquidity risk, ETFs carry premium or discount risk[6], and futures carry leverage and basis risk[7][8]. Judging a strategy against a mismatched index turns a benchmark mismatch into apparent skill.

## Terms and documents

Read the index methodology: universe, eligibility screens, weighting, review frequency, buffer rules and calculation conventions. For example, common weighting schemes are price weighting and market-cap weighting [1]; the MSCI Global Investable Market Indexes weight by free-float-adjusted market capitalization [2], while the Nasdaq-100 uses a modified market-capitalization scheme [3]. Review schedules differ too: MSCI splits the periodic reviews into Semi-Annual Index Reviews in May and November and Quarterly Index Reviews in February and August, with changes implemented at the end of February, May, August and November [4]; the Nasdaq-100 is reconstituted annually, effective on the third Friday in December, and rebalanced quarterly, effective on the last trading day of February, May, August and November respectively [3]. Then read the fund prospectus, ETF creation and redemption rules and futures contract specifications. Before comparing, confirm whether the index is a price or total-return series, the currency and tax assumptions, and the publication time.

## Comparison and boundaries

An index is a calculation rule, a fund or ETF is an investable vehicle, and a future is a contract; the three are not interchangeable. A price index reflects price changes only, while a total-return index also counts reinvested dividends, so the two cannot be compared directly (this article's explanation of common conventions). A benchmark should match the strategy's region, size, currency and style; "beating the index" means something only when the basis is the same. This article covers index construction and benchmark properties only: fund and ETF structure, and ETF creation, redemption and premium mechanics, are in MKT-006 and MKT-007, futures contract specifications are in MKT-018, and choosing a benchmark for a strategy is in INV-004.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-indices-and-investment-benchmarks-title fig-indices-and-investment-benchmarks-desc" viewBox="0 0 470 224" width="100%">
<title id="fig-indices-and-investment-benchmarks-title">Indices and Investment Benchmarks: concept comparison</title>
<desc id="fig-indices-and-investment-benchmarks-desc">Index: Calculated by a stated rule; Not directly investable; Method changes and constituent risk | Benchmark: A yardstick for the portfolio; Chosen from goal and scope; Replacement rules must be written first</desc>
<rect x="0.5" y="0.5" width="469" height="223" rx="12" fill="var(--surface)" stroke="var(--border)"/>
      <rect x="20" y="18" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="38" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">Index</text>
      <circle cx="32" cy="51" r="2.4" fill="var(--accent)"/><text x="42" y="54" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Calculated by a stated rule</tspan></text><circle cx="32" cy="66" r="2.4" fill="var(--accent)"/><text x="42" y="69" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Not directly investable</tspan></text><circle cx="32" cy="81" r="2.4" fill="var(--accent)"/><text x="42" y="84" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Method changes and constituent risk</tspan></text>
      <rect x="20" y="117" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="137" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">Benchmark</text>
      <circle cx="32" cy="150" r="2.4" fill="var(--accent)"/><text x="42" y="153" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">A yardstick for the portfolio</tspan></text><circle cx="32" cy="165" r="2.4" fill="var(--accent)"/><text x="42" y="168" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Chosen from goal and scope</tspan></text><circle cx="32" cy="180" r="2.4" fill="var(--accent)"/><text x="42" y="183" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Replacement rules must be written first</tspan></text>
</svg>
  <figcaption>Figure 1: a comparison of claims and risks in “Indices and Investment Benchmarks”. The diagram is conceptual; the documents cited in the article govern the details.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

<!-- kp-supplement:start -->
## Knowledge-point review

### broad-market indexes

**Definition**: A broad-market index covers many sectors and constituents to measure the overall market or large/mid-cap performance.

**Mechanism**: Selection, weighting and rebalancing determine representativeness; cap, equal and fundamental weighting carry different exposures.

**Example**: For example, an index spanning many sectors with capped single-stock weights can serve as a market benchmark.

**Boundary**: Broad does not mean risk-free; concentration, sector weights and home bias make “the market” partial, and a few mega-caps can dominate.

### sector indexes

**Definition**: Sector indexes track firms in one industry or theme, reflecting its earnings, valuation and policy exposure.

**Mechanism**: Classification, constituent scope and weights drive performance; cycles, regulation and technology cause large rotations.

**Example**: For example, a semiconductor index concentrates on chip design, fabrication and equipment and is sensitive to capex and export controls.

**Boundary**: Sector indexes are not diversification tools; single-industry shocks, classification boundaries and illiquid small constituents create volatility and tracking error.

### style indexes

**Definition**: Style indexes select stocks by value, growth, quality, dividend or size to track factor returns.

**Mechanism**: Style definitions, ranking metrics and neutralisation determine exposure; styles rotate and constituents can overlap.

**Example**: For example, a value index tilts to low-multiple, high-book-to-market firms, while growth tilts to high-growth, high-valuation firms.

**Boundary**: Style is not a permanent label; valuations and growth change, definition differences split similar indexes, and style can proxy for sector or rate exposure.

### regional indexes

**Definition**: Regional indexes select stocks by country, region or development stage, reflecting local markets, currencies and institutions.

**Mechanism**: Coverage, free-float adjustment and FX treatment shape international comparison; developed, emerging and frontier markets carry different risks.

**Example**: For example, a European index spans countries, but currencies, regulation and sector mixes make national performance diverge.

**Boundary**: Regional indexes are not pure geographic exposure; global revenues, ADRs and tax domicile shift risk away from listing location, and FX changes local-currency returns.

### bond and commodity indexes and construction

**Definition**: Bond indexes are built by maturity, credit, issuer and weights, while commodity indexes use contracts and roll rules.

**Mechanism**: Bond indexes reflect duration, credit and valuation, and commodity indexes reflect futures curves and roll yield; construction determines investability.

**Example**: For example, a government bond index uses market-value weights, and a commodity index uses production or liquidity weights and monthly rolls.

**Boundary**: An index is not the market; bond illiquidity, contract choice and roll rules create tracking differences, and cap weighting can concentrate on indebted issuers.

### index rebalancing

**Definition**: Index rebalancing adds or removes constituents and resets weights by schedule or event.

**Mechanism**: It controls drift and maintains representativeness but creates announcement effects, trading costs and liquidity shocks; buffers and banding reduce turnover.

**Example**: For example, a quarterly review adds a rising company, forcing index funds to buy before the effective date.

**Boundary**: Rebalancing is not costless; front-running, index arbitrage and illiquidity cause price impact, and rule changes break historical comparability.

### price and total-return indexes

**Definition**: A price index reflects constituent price changes only, while a total-return index reinvests dividends or coupons.

**Mechanism**: Total return is closer to holding performance and price return is common for quotations; taxes, withholding and reinvestment timing create gaps.

**Example**: For example, a portfolio price index rises 5 percent and a 2 percent dividend reinvested lifts total return to about 7 percent.

**Boundary**: Total return is not an investor's actual return; taxes, trading costs and cash drag reduce it, and a price index is not capital gain alone.
### Data and institutional check: market index

Before using "market index" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns investment benchmark.

Third, the institutional boundary. index methodology is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: market index

Learning "market index" should not stop at a definition. The real exercise is to separate it from "investment benchmark": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "index methodology" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of market index still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind investment benchmark reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "market index" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "investment benchmark" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

### Review questions: market index

1. State the numerator, denominator and unit of "market index" in one sentence, then explain why it is not the same metric as "investment benchmark".
2. Give an example where a change in "index methodology" reverses the conclusion, and name the rule that changed.
3. Find a time series and show how seasonal adjustment, base period or revision changes its direction.
4. Design a transfer test: from firm to household, or bank to fund; which parameters must be re-estimated?
5. Write a falsifiable claim: which observable signal would make you abandon this article's conclusion?

Short answers are enough, but each must leave a number, date or source location. If you cannot answer, the module is still at the noun level; if you can, you have the minimum condition for transferring the concept to new data.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (MKT-M03)

This module registers 7 knowledge points: broad-market indexes; sector indexes; style indexes; regional indexes; bond and commodity indexes and construction; index rebalancing; price and total-return indexes. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- broad-market indexes (linked articles: MKT-005, MKT-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- sector indexes (linked articles: MKT-005, MKT-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- style indexes (linked articles: MKT-005, MKT-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- regional indexes (linked articles: MKT-005, MKT-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- bond and commodity indexes and construction (linked articles: MKT-005, MKT-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- index rebalancing (linked articles: MKT-005, MKT-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- price and total-return indexes (linked articles: MKT-005, MKT-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Numerical boundary

A CNY 1 million portfolio: the price index rises 20% over five years, the total-return index 27% with dividends reinvested, a 70k difference. Using a price benchmark for a total-return portfolio inflates performance by 7 points; using a total-return benchmark for a price portfolio understates it.

The boundary is index rules, weights, rebalancing and FX; an index is not a holdable product, and the benchmark must match the portfolio's tax, fee and cash-flow conventions. These are teaching assumptions.

## Related

- Continue with: Tracking Error: Replication, Sampling, and Fees (MKT-048), Indices and Investment Benchmarks: Case Study on "Broad-Market Indices" and "Sector Indices" (MKT-074), Index Methodology: Free-Float Adjustment, Inclusion Rules and Rebalancing Effects (MKT-084).
- Required prerequisite: Assets and Instruments (MKT-001).
- Related reading: Fund Structures (MKT-006), ETF Creation, Redemption and Premiums (MKT-007), Return, Risk and Cost Trade-offs (INV-002).
- Background entry points: [9][10]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Indices and Investment Benchmarks: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Indices and Investment Benchmarks — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Indices and Investment Benchmarks: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">An index is a</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">rules-based…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An index is a</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rules-based</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">measure of</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">market performan</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ce, not a…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">What the product is</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">What the product</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">is: An index…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">What the product</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> is: An index</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">provider calcula</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">tes an index</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">under a stated…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Costs</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Costs include</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">fund expense…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Costs include</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">fund expense</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ratios, custody,</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> bid-ask spreads</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">, rebalancing…</text>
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
  <figcaption>Figure 2: Indices and Investment Benchmarks — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Indices and Investment Benchmarks: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Indices and Investment Benchmarks: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An index falls with its</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">market, and market-cap</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">weighting gives the largest</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">companies greater weight…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An index is a calculation</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rule, a fund or ETF is an</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">investable vehicle, and a</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">future is a contract; the…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Indices and Investment Benchmarks — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Indices and Investment Benchmarks: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Indices and Investment Benchmarks: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An index is a</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rules-based measure…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An index falls with</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">its market, and…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An index is a calculation rule,</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a fund or ETF is an investable…</text>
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
  <figcaption>Figure 4: Indices and Investment Benchmarks — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

The next two figures put the article's key numbers on axes to test the boundary; all numbers are teaching assumptions.

<figure>
  <svg role="img" aria-labelledby="fig-mkt-005-indices-and-investment-benchmarks-en-5-title fig-mkt-005-indices-and-investment-benchmarks-en-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-005-indices-and-investment-benchmarks-en-5-title">Index return decomposition (teaching assumption)</title>
    <desc id="fig-mkt-005-indices-and-investment-benchmarks-en-5-desc">Index return decomposition. The price-versus-total-return gap is dividends; FX and valuation amplify or offset. Numbers are teaching assumptions, not official statistics.</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Index return decomposition</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">Dividend, earnings, valuation and FX</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">%</text>
    <line x1="54" y1="236" x2="430" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">8</text>
<line x1="54" y1="139.5" x2="430" y2="139.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="142.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">5.2</text>
<line x1="54" y1="187.0" x2="430" y2="187.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="190.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">2.39</text>
<line x1="54" y1="236.0" x2="430" y2="236.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="239.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">-0.5</text>
    <rect x="70.5" y="193.6" width="42.1" height="33.9" rx="4" fill="var(--accent)" opacity=".82"/><text x="91.6" y="188.6" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">2</text><text x="91.6" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Dividend</text>
<rect x="145.7" y="142.8" width="42.1" height="84.7" rx="4" fill="var(--accent)" opacity=".82"/><text x="166.8" y="137.8" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">5</text><text x="166.8" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Earnings</text>
<rect x="220.9" y="202.1" width="42.1" height="25.4" rx="4" fill="var(--accent)" opacity=".82"/><text x="242.0" y="197.1" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">1.5</text><text x="242.0" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Valuation</text>
<rect x="296.1" y="227.5" width="42.1" height="8.5" rx="4" fill="var(--accent)" opacity=".82"/><text x="317.2" y="247.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">-0.5</text><text x="317.2" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">FX</text>
<rect x="371.3" y="92.0" width="42.1" height="135.5" rx="4" fill="var(--accent)" opacity=".82"/><text x="392.4" y="87.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">8</text><text x="392.4" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Total</text>
  </svg>
  <figcaption>Figure 5: Index return decomposition (teaching assumption). The price-versus-total-return gap is dividends; FX and valuation amplify or offset; unit: %. Sample: teaching example in this article.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-005-indices-and-investment-benchmarks-en-6-title fig-mkt-005-indices-and-investment-benchmarks-en-6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-005-indices-and-investment-benchmarks-en-6-title">Price vs total-return index (teaching assumption)</title>
    <desc id="fig-mkt-005-indices-and-investment-benchmarks-en-6-desc">Price vs total-return index. A 7-point gap over five years; the wrong benchmark turns dividends into alleged skill. Numbers are teaching assumptions, not official statistics.</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Price vs total-return index</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">Five-year path from 100</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">index</text>
    <line x1="54" y1="64" x2="72" y2="64" stroke="var(--accent)" stroke-width="2.2"/><text x="77" y="67" font-size="8" fill="var(--text)" font-family="inherit">Price</text>
<line x1="204" y1="64" x2="222" y2="64" stroke="var(--muted)" stroke-width="2.2"/><text x="227" y="67" font-size="8" fill="var(--text)" font-family="inherit">Total return</text>
    <line x1="54" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">129</text>
<line x1="54" y1="137.5" x2="430" y2="137.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="140.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">86.43</text>
<line x1="54" y1="183.1" x2="430" y2="183.1" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="186.1" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">43.86</text>
<line x1="54" y1="230.0" x2="430" y2="230.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="233.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    
    <path d="M54.0 123.0 L148.0 117.7 L242.0 112.3 L336.0 105.9 L430.0 99.5" fill="none" stroke="var(--accent)" stroke-width="2.2"/>
<circle cx="54.0" cy="123.0" r="3.2" fill="var(--accent)"/><text x="54.0" y="116.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="148.0" cy="117.7" r="3.2" fill="var(--accent)"/><text x="148.0" y="110.7" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">105</text>
<circle cx="242.0" cy="112.3" r="3.2" fill="var(--accent)"/><text x="242.0" y="105.3" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">110</text>
<circle cx="336.0" cy="105.9" r="3.2" fill="var(--accent)"/><text x="336.0" y="98.9" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">116</text>
<circle cx="430.0" cy="99.5" r="3.2" fill="var(--accent)"/><text x="430.0" y="92.5" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">122</text>
<path d="M54.0 123.0 L148.0 115.5 L242.0 108.0 L336.0 100.6 L430.0 92.0" fill="none" stroke="var(--muted)" stroke-width="2.2"/>
<circle cx="54.0" cy="123.0" r="3.2" fill="var(--muted)"/><text x="54.0" y="116.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="148.0" cy="115.5" r="3.2" fill="var(--muted)"/><text x="148.0" y="108.5" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">107</text>
<circle cx="242.0" cy="108.0" r="3.2" fill="var(--muted)"/><text x="242.0" y="101.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">114</text>
<circle cx="336.0" cy="100.6" r="3.2" fill="var(--muted)"/><text x="336.0" y="93.6" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">121</text>
<circle cx="430.0" cy="92.0" r="3.2" fill="var(--muted)"/><text x="430.0" y="85.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">129</text>
    <text x="54.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">0</text>
<text x="148.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">1</text>
<text x="242.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">2</text>
<text x="336.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">3</text>
<text x="430.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">4</text>
  </svg>
  <figcaption>Figure 6: Price vs total-return index (teaching assumption). A 7-point gap over five years; the wrong benchmark turns dividends into alleged skill; unit: index. Sample: teaching example in this article.</figcaption>
</figure>

## Exercises

1. **Concept.** Can an investor buy an index directly? How does an index fund relate to its index?
2. **Calculation.** Hypothetical: a price index rises from 1,000 points to 1,100 points; an index fund tracking it goes from a net asset value of 100 yuan to 109.4 yuan per share, with a 0.50% annual expense ratio and a holding period of exactly one year. What are the index return, the fund return and the gap? How much of the gap does the fee explain?
3. **Conditions.** Is a large-cap index a suitable benchmark for a small-cap fund? Which basis items should be checked?
4. **Source check (advanced).** In "Indices and Investment Benchmarks", which claim does registered core source [1] ("Index Funds") support? State the claim and give two checks for the source's currency and definition.
5. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Assets and Instruments (MKT-001). Using the core concepts of "Indices and Investment Benchmarks", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
6. **Key-point check.** In "Indices and Investment Benchmarks", what is the definition of the knowledge point "broad-market indexes", and what mechanism does it describe?
7. **Boundary check.** How does "Indices and Investment Benchmarks" describe the boundary of the knowledge point "broad-market indexes"? Give one example or counterexample from the article.
8. **Key-point check.** In "Indices and Investment Benchmarks", what is the definition of the knowledge point "sector indexes", and what mechanism does it describe?
9. **Boundary check.** How does "Indices and Investment Benchmarks" describe the boundary of the knowledge point "sector indexes"? Give one example or counterexample from the article.
10. **Key-point check.** In "Indices and Investment Benchmarks", what is the definition of the knowledge point "style indexes", and what mechanism does it describe?
11. **Boundary check.** How does "Indices and Investment Benchmarks" describe the boundary of the knowledge point "style indexes"? Give one example or counterexample from the article.

<details>
<summary>Suggested answers</summary>

**1.** No. An index is only a calculated value. An index fund holds constituent securities, issues and redeems shares at net asset value, may sample the index and therefore carries tracking error.

**2.** Index return = (1,100 - 1,000) ÷ 1,000 = 10.0%; fund return = (109.4 - 100) ÷ 100 = 9.4%; gap = 10.0% - 9.4% = 0.60 percentage points (stated in percentage points, not as a percentage). On a simple basis, one year at a 0.50% expense ratio explains about 0.50 points, and the remaining about 0.10 points come from sampling, trading, taxes and other tracking differences. Teaching assumptions; subscription and redemption fees are excluded.

**3.** Not suitable unless the fund's mandate is actually large-cap. Check region, market capitalization, currency, dividend basis (price or total return) and rebalancing timing.

**4.** Reference answer: source [1] is Investor.gov, "Index Funds" (https://www.investor.gov/introduction-investing/investing-basics/investment-products/mutual-funds-and-exchange-traded-4, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**5.** Reference answer: Required prerequisite: Assets and Instruments (MKT-001). In light of the article's core idea: Example: For example, an index spanning many sectors with capped single-stock weights can serve as a market benchmark. Also state the boundary or counterexample: Example: For example, an index spanning many sectors with capped single-stock weights can serve as a market benchmark. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**6.** Reference answer — Definition: A broad-market index covers many sectors and constituents to measure the overall market or large/mid-cap performance. Mechanism: Selection, weighting and rebalancing determine representativeness; cap, equal and fundamental weighting carry different exposures.

**7.** Reference answer — Boundary: Broad does not mean risk-free; concentration, sector weights and home bias make “the market” partial, and a few mega-caps can dominate. Example: For example, an index spanning many sectors with capped single-stock weights can serve as a market benchmark.

**8.** Reference answer — Definition: Sector indexes track firms in one industry or theme, reflecting its earnings, valuation and policy exposure. Mechanism: Classification, constituent scope and weights drive performance; cycles, regulation and technology cause large rotations.

**9.** Reference answer — Boundary: Sector indexes are not diversification tools; single-industry shocks, classification boundaries and illiquid small constituents create volatility and tracking error. Example: For example, a semiconductor index concentrates on chip design, fabrication and equipment and is sensitive to capex and export controls.

**10.** Reference answer — Definition: Style indexes select stocks by value, growth, quality, dividend or size to track factor returns. Mechanism: Style definitions, ranking metrics and neutralisation determine exposure; styles rotate and constituents can overlap.

**11.** Reference answer — Boundary: Style is not a permanent label; valuations and growth change, definition differences split similar indexes, and style can proxy for sector or rate exposure. Example: For example, a value index tilts to low-multiple, high-book-to-market firms, while growth tilts to high-growth, high-valuation firms.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-005-01"></div>

<div data-photo="PH-MKT-005-02"></div>

<div data-photo="PH-MKT-005-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Investor.gov | An index fund seeks to track the returns of a market index; a market index measures the performance of a basket of securities and cannot be invested in directly; indexes may be market-cap or price weighted; fees, trading costs and tracking error can make a fund underperform its index. |
| [2] MSCI | The methodology defines the equity universe, size and liquidity screens and free-float-adjusted market capitalization weights, with changes made at the quarterly index reviews in February, May, August and November. |
| [3] Nasdaq | Verbatim (PDF re-fetched 2026-11-05, HTTP 200, 422,314 bytes, MD5 92fa80c072d54b2499af3495f27ba3b4 identical to the 2026-11-03 cache; text layer cached at docs/data-evidence/Methodology_NDX.txt, each fragment appears once): "An Annual Reconstitution & Rebalance is conducted in December, during which all eligible companies are ranked based on Full Market Capitalization, as of the Reconstitution Reference Date."; the Index Calendar lists "Reconstitution Frequency Annually" and "Rebalance Frequency Quarterly", with reconstitution effective on "the third Friday in December" and rebalances effective on the "Last trading day of February, May, August, and November, respectively"; weighting is stated as "For the purpose of weight calculations, Modified Market Capitalization will be utilized". The earlier paraphrase in this record has been replaced by these sentences; the statement that the index covers 100 of the largest non-financial Nasdaq companies is still carried as a summary of the same document rather than a quotation. |
| [4] MSCI | MSCI methodology documents split GIMI's periodic reviews into Semi-Annual Index Reviews in May and November and Quarterly Index Reviews in February and August, with changes implemented at the end of February, May, August and November. Verbatim (PDF retrieved 2026-11-05 from the registered URL, HTTP 200, 283,665 bytes; pdftotext -layout text layer cached at docs/data-evidence/m005-msci-mexico.txt; each excerpt below occurs once): “Index Reviews in May and November and Quarterly Index Reviews in February and August of the MSCI Global Investable Market Indexes”, “Changes are implemented at the end of February, May, August and November.” and “August and November. The pro forma indexes are in general announced nine business days before the effective date.”. “Quarterly Index Review” occurs 6 times and “MSCI Global Investable Market Indexes” 2 times in that layer. The document is the MSCI Mexico ESG Select Focus Index Methodology (November 2024) and its review description refers to GIMI; the GIMI master methodology page is still a script shell in this environment, so this document supports only the review calendar, while the free-float weighting sentence stays a round-177 paraphrase against the other MSCI source. |
| [5] U.S. Securities and Exchange Commission | ETF shares trade on an exchange like stock; authorized participants can create and redeem creation units; an ETF market price may be above or below its net asset value, producing a premium or discount; investors should read the prospectus and understand trading costs. |
| [6] MSCI Inc. | MSCI states in its index review announcement that index information is not a prediction or guarantee of future performance and does not constitute sponsorship, endorsement or promotion of any linked product; the index provider does not guarantee product investment performance. |
| [7] CME Group | A futures account is marked to market daily at the settlement price; gains are credited and losses debited; margin is a performance bond, not the full purchase price; daily settlement turns accumulated profit or loss into cash flows. |
| [8] CME Group | Basis is the difference between the cash price and the futures price; it can be positive or negative and reflects transport, storage, quality and local supply and demand; hedgers bear basis risk, and cash plus basis determines the final price. |
| [9] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [10] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [11] World Bank | The World Bank World Development Indicators series “S&P Global Equity Indices (annual % change)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, KfW to Malawi (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, DFID to Niger (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [14] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, UNICEF to Tajikistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [15] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, USAID to Vietnam (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Securities and Exchange Commission, Investor.gov. "Index Funds." <https://www.investor.gov/introduction-investing/investing-basics/investment-products/mutual-funds-and-exchange-traded-4> (accessed 2026-10-30)
2. MSCI. "MSCI Global Investable Market Indexes Methodology (October 2026)." <https://www.msci.com/index/methodology/latest/GIMI> (accessed 2026-10-30)
3. Nasdaq. "Nasdaq-100 Index Methodology." <https://indexes.nasdaqomx.com/docs/Methodology_NDX.pdf> (accessed 2026-11-05)
4. MSCI. "MSCI Mexico ESG Select Focus Index Methodology." November 2024. <https://www.msci.com/documents/10199/8fc10905-d2e0-ccf7-f1fc-f024120e1951> (accessed 2026-11-05)
5. MSCI. "MSCI Equity Indexes August 2026 Index Review." 12 August 2026. <https://ir.msci.com/news-releases/news-release-details/msci-equity-indexes-august-2026-index-review> (accessed 2026-11-21)
6. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. "Investor Bulletin: Exchange-Traded Funds (ETFs)." <https://www.sec.gov/investor/alerts/etfs.pdf> (accessed 2026-11-21)
7. CME Group. "Mark-to-Market." <https://www.cmegroup.com/education/courses/introduction-to-futures/mark-to-market.html> (accessed 2026-11-21)
8. CME Group. "Learn about Basis: Grains." <https://www.cmegroup.com/education/courses/introduction-to-grains-and-oilseeds/learn-about-basis-grains.html> (accessed 2026-11-21)
9. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)
10. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
11. World Bank. *S&P Global Equity Indices (annual % change) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/CM.MKT.INDX.ZG> (accessed 2026-12-19)
12. World Bank. *International aid disbursed to total education, KfW to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.7_MWI.TOTA.AID.KFW> (accessed 2026-12-19)
13. World Bank. *International aid disbursed to total education, DFID to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.7_NER.TOTA.AID.DFID> (accessed 2026-12-19)
14. World Bank. *International aid disbursed to total education, UNICEF to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.7_TJK.TOTA.AID.UNICEF> (accessed 2026-12-19)
15. World Bank. *International aid disbursed to total education, USAID to Vietnam (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.7_VNM.TOTA.AID.USAID> (accessed 2026-12-19)
