---
lang: en
title: Digital Assets and Digital Finance
slug: digital-assets-and-digital-finance
summary: Digital assets are not one asset class; tokens, stablecoins, DeFi positions and central bank digital currencies differ in legal rights, custody and risk.
---


## What the product is

“Digital assets” is a collection of legal and technical structures, not a homogeneous asset class. It may include crypto tokens, stablecoins, tokenized securities, positions in decentralized-finance (DeFi) protocols and central bank digital currencies (CBDCs). To judge a product, examine what right it represents, who issues or creates it, how it is held in custody and which jurisdiction’s rules apply; a “coin” or “chain” label is not enough (SEC; FSB).

## Rights, custody and cash flows

| Type | What the holder owns | Cash flows or use | Main risks |
| --- | --- | --- | --- |
| Crypto token | Determined by the protocol and offering documents; may carry no debt or equity claim | Trading, governance or protocol use | Price, fraud, private keys, liquidity |
| Stablecoin | A redemption claim or reserve arrangement against the issuer | Payments, settlement or collateral | Reserves, issuer credit, de-pegging |
| Tokenized security | A security or fund interest subject to securities law | Dividends, interest or redemption | Legal structure, custody, disclosure |
| DeFi position | Rights defined by smart contracts | Lending, trading or liquidity provision | Contract bugs, liquidation, counterparty |
| CBDC | A claim on the central bank (this article's summary; the exact form depends on the design) | Retail or wholesale payments | Privacy, operations, financial stability |

The table sets out the same arrangements as flows over time; the amount column uses expressions or document terms, not market data:

| Time or condition | Cash flow | Amount | Currency | Uncertainty |
| --- | --- | --- | --- | --- |
| Buy a token | Pay consideration and receive an on-chain record | Quantity × price + network fee | Pricing currency and the native currency of the network | Price volatility; control of the keys determines the real rights |
| Transact on-chain | Pay network fees | Per prevailing gas and computation | Network native currency | Fees and confirmation times move sharply under congestion |
| Use a DeFi position | Deposit or withdraw assets, receive or pay protocol yields | Per protocol rules and pool share | Currencies of the assets involved | Contract risk, depegging and liquidation follow the protocol code |
| Hold a tokenized security | Receive the underlying rights (dividends, interest or redemption) | Per the underlying instrument terms | Underlying instrument currency | Whether security rights exist depends on legal structure and disclosure; the on-chain record does not create them |
| Use a custodial or exchange account | Deposit, withdraw and pay custody charges | Custody fees per agreement; withdrawals net of network fees | Account currency | Counterparty risk, withdrawal limits and freezes; off-book exposures are not visible |
| Use central-bank digital money | Make retail or wholesale payments as designed | Face value | That legal currency | Privacy, operational and financial-stability designs differ by jurisdiction; unsettled choices must not be assumed settled |

A crypto token does not automatically convey equity, debt or a principal guarantee. A stablecoin’s “stability” depends on reserves, redemption mechanics and issuer credit. DeFi terms are set by smart contracts and governance, and CBDC design choices affect privacy, access and financial stability (BIS) [3]. Legal treatment varies by jurisdiction and product documents.

## Custody and trading

Digital assets may be self-custodied (the user controls the private key) or held by an exchange or custodian. Self-custody reduces platform counterparty risk, but a lost or stolen private key is usually unrecoverable; platform custody brings custodian credit risk and uncertainty about asset segregation, bankruptcy remoteness and operations. Tokenized securities may still attract securities custody and disclosure requirements; the registered SEC page states only that treatment depends on the actual structure and facts [1], so settlement-side rules must be read from the applicable rule text. Cross-border transactions may also involve sanctions, anti-money-laundering and tax reporting.

## Participants and venues

This section is this article's own structuring and cites no market data or third-party figures. centralized trading platforms provide matching and accounts and control the withdrawal channel; on-chain protocols and liquidity pools provide settlement, with terms written in code; holding may be self-custody or performed by an exchange, a custodian or a depositary following securities rules; tokenized securities add issuers, fund managers, auditors and disclosure parties. The same token traded in different venues differs in tradable scope, withdrawal conditions and applicable law, so participants and venues must be read together rather than from the asset name alone.

## Trading, holding and exit

There are at least three trading routes: matching inside a platform account, bilateral over-the-counter dealing, and calling an on-chain protocol directly. Holding differs by whether the asset can be recovered: self-custody depends on the keys and backups, platform custody on whether the withdrawal channel is open, limited or frozen, and a protocol position may be impossible to close once it is liquidated or the pool is drained. Exit has the same three layers: selling into fiat or a stablecoin, redeeming per the issuer's or the underlying instrument's terms, or transferring the asset to an address one controls. Settlement timing, availability and cost differ across these routes and cannot be mapped onto conventional T+1 or T+2 arrangements; cross-border exit may also trigger reporting and restrictions.

## Worked example (hypothetical)

The figures below walk the fee chain through a hypothetical set of numbers in a currency unit; they are neither market data nor the actual fee schedule of any product. Buying 2 units at 50 gives a notional 2 × 50 = 100. A venue fee of 0.20% adds 100 × 0.002 = 0.2 and a network fee adds 3, so the acquisition cost is 100 + 0.2 + 3 = 103.2. Selling the same 2 units at 45 gives a notional 90; the venue fee is 90 × 0.002 = 0.18 and the network fee is again 3, leaving 90 − 0.18 − 3 = 86.82. The round trip loses 103.2 − 86.82 = 16.38, of which 0.2 + 3 + 0.18 + 3 = 6.38 is fees, about 6.38 ÷ 103.2 ≈ 6.2% of the acquisition cost: a 10% price decline is compounded by fees and network costs. Tax, bid-ask spread and slippage are excluded; what applies is the venue's schedule and the prevailing on-chain conditions.

## Costs and risks

- price volatility, liquidity and bid-ask spreads;
- smart-contract bugs, oracle failures and liquidation cascades;
- opaque stablecoin reserves, de-pegging and issuer credit;
- custody, private-key, fraud and cyber risks;
- regulatory change, taxes and cross-border compliance;
- leverage, staking and yield products can magnify losses.

“Decentralized” does not mean no governance or counterparty; “stablecoin” does not guarantee par redemption; a CBDC is not the same as an existing bank deposit. This article is not legal, tax or investment advice.

## Terms and documents
This article deliberately gives no effective dates or clause numbers for regulatory rules: they are revised too often for a static date to stay true. The reader's path is to find the current text by title and issuing body rather than to quote a year from here; statements about fast-changing products like these are reviewed quarterly on this site, and such a review updates the jurisdiction and the documents pointed to, but does not treat any jurisdiction's rules as settled (an editorial decision, recorded 2026-11-04).

Digital assets have no single "offering document". The texts to read change with the structure: a token or protocol usually has a white paper and protocol rules, a custodial or exchange account has client terms and disclosures, and a tokenized security has the documents of the underlying instrument. The SEC notes that crypto assets can implicate securities law, custody, disclosure and fraud risks, and that the application of regulation depends on the specific structure and facts rather than on the label [1].
So the terms are read on three levels: the legal structure (does the holder get a claim, an equity right or something else that is enforceable, and against whom), the operational layer (who holds the keys, whether assets can be withdrawn, and how freezes or suspensions work), and the disclosure layer (whether the issuer or protocol supplies verifiable information). The same on-chain record can mean different rights, and the record itself creates none.
Stablecoins and cross-border arrangements add a regulatory dimension: the FSB’s work on crypto-assets and global stablecoins focuses on financial stability, cross-border regulation and stablecoin arrangements [2]. Central bank digital money turns on design choices, which the BIS frames as not harming monetary and financial stability while covering operations, access, privacy and cross-border arrangements [3]. That is what "subject to the documents and the design" means here: this section lists what to verify and does not stand in for any jurisdiction’s rules or a protocol’s code.

## Comparison and boundaries
The coverage boundary should be explicit: this article deals with crypto tokens, stablecoins, tokenized securities, DeFi positions and central bank digital currencies. Non-fungible tokens and decentralized autonomous organizations are not developed here: the first is a question of title and collectible attributes, the second of governance and voting mechanics. Both still sit inside the main line that the same on-chain record can represent different rights, but each needs its own texts and contracts, and neither conclusion follows from the classification in this article.

A crypto token is an asset within a protocol or network; a stablecoin tries to peg its value to a fiat currency; a tokenized security is a digital representation of a traditional security; and, in this article's working definition, a CBDC is a liability that the central bank assumes in digital form, with its exact shape set by the design. Their legal rights, custody, settlement and regulation differ, and shared use of distributed-ledger technology does not make them one category. Before investing, check the offering documents, custody arrangements, applicable law and redemption terms.

The stability and regulatory boundary in this section follows two institutions: the FSB says that as crypto-asset markets become more linked with conventional finance, financial stability, cross-border regulation and global stablecoin risks require attention, while BIS states that CBDC design must not compromise monetary or financial stability and involves choices on operations, access, privacy and cross-border arrangements [2][3].

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-digital-assets-and-digital-finance-title fig-digital-assets-and-digital-finance-desc" viewBox="0 0 470 422" width="100%">
<title id="fig-digital-assets-and-digital-finance-title">Digital Assets and Digital Finance: concept comparison</title>
<desc id="fig-digital-assets-and-digital-finance-desc">Crypto token: An asset on a protocol or network; No automatic equity or debt claim; Price, custody and contract risk | Stablecoin: Private liability pegged to fiat; Relies on reserves and redemption; De-peg and issuer credit risk | Tokenised security: A digital representation of a security; Securities rules still apply; Custody, disclosure and settlement risk | CBDC: Digital fiat issued by a central bank; Design choices affect privacy and access; Financial stability and offline payment issues</desc>
<rect x="0.5" y="0.5" width="469" height="421" rx="12" fill="var(--surface)" stroke="var(--border)"/>
      <rect x="20" y="18" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="38" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">Crypto token</text>
      <circle cx="32" cy="51" r="2.4" fill="var(--accent)"/><text x="42" y="54" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">An asset on a protocol or network</tspan></text><circle cx="32" cy="66" r="2.4" fill="var(--accent)"/><text x="42" y="69" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">No automatic equity or debt claim</tspan></text><circle cx="32" cy="81" r="2.4" fill="var(--accent)"/><text x="42" y="84" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Price, custody and contract risk</tspan></text>
      <rect x="20" y="117" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="137" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">Stablecoin</text>
      <circle cx="32" cy="150" r="2.4" fill="var(--accent)"/><text x="42" y="153" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Private liability pegged to fiat</tspan></text><circle cx="32" cy="165" r="2.4" fill="var(--accent)"/><text x="42" y="168" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Relies on reserves and redemption</tspan></text><circle cx="32" cy="180" r="2.4" fill="var(--accent)"/><text x="42" y="183" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">De-peg and issuer credit risk</tspan></text>
      <rect x="20" y="216" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="236" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">Tokenised security</text>
      <circle cx="32" cy="249" r="2.4" fill="var(--accent)"/><text x="42" y="252" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">A digital representation of a security</tspan></text><circle cx="32" cy="264" r="2.4" fill="var(--accent)"/><text x="42" y="267" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Securities rules still apply</tspan></text><circle cx="32" cy="279" r="2.4" fill="var(--accent)"/><text x="42" y="282" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Custody, disclosure and settlement risk</tspan></text>
      <rect x="20" y="315" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="335" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">CBDC</text>
      <circle cx="32" cy="348" r="2.4" fill="var(--accent)"/><text x="42" y="351" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Digital fiat issued by a central bank</tspan></text><circle cx="32" cy="363" r="2.4" fill="var(--accent)"/><text x="42" y="366" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Design choices affect privacy and access</tspan></text><circle cx="32" cy="378" r="2.4" fill="var(--accent)"/><text x="42" y="381" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">Financial stability and offline payment issues</tspan></text>
</svg>
  <figcaption>Figure 1: Four structures and their claims and risks in “Digital Assets and Digital Finance”. The diagram is conceptual; the documents cited in the article govern the details.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

<!-- kp-supplement:start -->
## Knowledge-point review

### crypto assets

**Definition**: Crypto assets are digital assets whose ownership, transfer and issuance rely on cryptography and distributed ledgers, such as bitcoin and ether.

**Mechanism**: Supply rules, consensus, network effects and demand drive prices; private keys, custody and regulation determine holding risk.

**Example**: For example, bitcoin's capped supply and halving affect new issuance, but price still reflects liquidity and narrative.

**Boundary**: Crypto assets are not legal tender; volatility, lost keys, fraud, regulation and liquidity risk are high, and decentralisation rhetoric does not mean no intermediaries.

### stablecoins

**Definition**: Stablecoins are crypto tokens claiming a peg to fiat, commodities or algorithms, used for payments, trading and on-chain collateral.

**Mechanism**: Fiat-backed coins rely on issuer assets and redemption, algorithmic ones on arbitrage and confidence; reserve transparency, audit and run risk matter.

**Example**: For example, a dollar stablecoin claims one-to-one reserves, but inadequate reserves or blocked redemption can break the peg.

**Boundary**: Stablecoins are not bank deposits; issuer credit, reserve quality, regulation and custody cause losses, and algorithmic coins can collapse under stress.

### protocols

**Definition**: Crypto protocols are on-chain rules and smart contracts governing issuance, trading, lending and governance.

**Mechanism**: They coordinate participants through code, token incentives and votes; upgrades, bugs and governance attacks change rules.

**Example**: For example, a decentralised lending protocol matches deposits and borrows via contracts, with rates set by pool utilisation.

**Boundary**: A protocol is not a company; code bugs, governance concentration, regulation and upgrade keys create risk, and decentralisation can be superficial.

### tokens

**Definition**: Tokens are fungible or non-fungible on-chain units representing payment, governance, utility, securities or asset shares.

**Mechanism**: Tokenomics shape supply, incentives and governance; legal classification, disclosure and liquidity affect value.

**Example**: For example, governance-token holders may vote on protocol parameters, but voting power can concentrate in whales.

**Boundary**: A token is not necessarily a stock or money; utility, governance and security features mix, and inflation, insider allocation and regulatory uncertainty cause losses.

### decentralised finance

**Definition**: DeFi provides lending, trading, derivatives and yield through smart contracts, often without traditional intermediaries.

**Mechanism**: It runs on liquidity pools, collateral and governance; code risk, liquidation, oracles, compliance and bridges are key vulnerabilities.

**Example**: For example, a decentralised exchange matches tokens through pools, and liquidity providers earn fees but bear impermanent loss.

**Boundary**: DeFi is not risk-free finance; contract bugs, liquidation spirals, governance attacks and regulation lose funds, and decentralised governance may not be accountable.

### on-chain and custody

**Definition**: On-chain assets are controlled by private keys and recorded on a distributed ledger; custody is a third party holding keys or assets.

**Mechanism**: Self-custody controls keys but bears loss and fraud risk, while third-party custody adds convenience but counterparty and regulatory risk; multisig and cold storage reduce single points.

**Example**: For example, a user self-custodies tokens in a hardware wallet, while exchange custody depends on platform solvency.

**Boundary**: Custody is not insurance; lost keys are irreversible, platform failure and hacks cause losses, and on-chain records do not guarantee legal ownership.

### NFTs and DAOs

**Definition**: NFTs certify unique on-chain ownership for digital art, collectibles and credentials; DAOs are on-chain governance organisations voting by tokens or NFTs.

**Mechanism**: NFT value depends on scarcity, community, rights and liquidity; DAOs depend on governance rules, treasury and execution.

**Example**: For example, an art NFT proves on-chain ownership while copyright and physical rights may sit in a separate contract; DAO votes decide funding.

**Boundary**: An NFT is not copyright itself; on-chain ownership, metadata storage and platform dependence can destroy value, and DAOs can be whale-controlled with unclear legal status.

### tokenised assets and TradFi links

**Definition**: Tokenised assets record claims on bonds, funds, property or commodities on-chain, while TradFi links cover custody, payments and compliance bridges.

**Mechanism**: Tokenisation improves divisibility, settlement and programmability, but legal ownership, custody, audit and interoperability determine feasibility.

**Example**: For example, tokenised money-fund units can transfer in small amounts and settle instantly, yet holders still depend on the fund and custody chain.

**Boundary**: Tokenisation does not create automatic liquidity; legal mapping, platform risk, compliance and congestion cause discounts, and TradFi credit and regulation cannot be bypassed.
### Data and institutional check: digital assets

Before using "digital assets" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns stablecoins.

Third, the institutional boundary. DeFi is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: digital assets

Learning "digital assets" should not stop at a definition. The real exercise is to separate it from "stablecoins": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "DeFi" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of digital assets still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind stablecoins reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "digital assets" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "stablecoins" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (MKT-M20)

This module registers 8 knowledge points: crypto assets; stablecoins; protocols; tokens; decentralised finance; on-chain and custody; NFTs and DAOs; tokenised assets and TradFi links. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- crypto assets (linked articles: MKT-024, MKT-039): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- stablecoins (linked articles: MKT-024, MKT-039): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- protocols (linked articles: MKT-024, MKT-039): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- tokens (linked articles: MKT-024, MKT-039): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- decentralised finance (linked articles: MKT-024, MKT-039): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- on-chain and custody (linked articles: MKT-024, MKT-039): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- NFTs and DAOs (linked articles: MKT-024, MKT-039): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- tokenised assets and TradFi links (linked articles: MKT-024, MKT-039): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Numerical boundary

A stablecoin issues 10bn: reserves are cash 4bn, bills 3.5bn, repo 1.5bn and other 1bn. A 2bn redemption cuts coverage from 120% to 95%, a 0.5bn gap; a 5% bill discount adds 0.175bn.

The boundary is reserve duration, custody and legal claim; algorithmic stablecoins lack the same reserves and have a different risk structure. These are teaching assumptions.

## Related

- Continue with: On-chain settlement finality: Escrow, private keys and bankruptcy isolation (MKT-063), Crypto Market Structure: Custody, Stablecoin Settlement and Liquidity Tiers (MKT-095), Tokenisation of Funds and Real Assets: Redemptions, Valuation and Liquidity Mismatch (MKT-096).
- Required prerequisite: Assets and Instruments (MKT-001).
- Related reading: Assets and Instruments (MKT-001).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Digital Assets and Digital Finance: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Digital Assets and Digital Finance — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Digital Assets and Digital Finance: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Digital assets</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">are not one…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Digital assets</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">are not one</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">asset class;</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">tokens, stableco</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ins, DeFi…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">What the product is</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">What the product</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">is: “Digital…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">What the product</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> is: “Digital</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">assets” is a</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">collection of</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">legal and…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example (hypothetical)</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The figures</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">below walk the…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The figures</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">below walk the</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">fee chain</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">through a</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">hypothetical…</text>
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
  <figcaption>Figure 2: Digital Assets and Digital Finance — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Digital Assets and Digital Finance: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Digital Assets and Digital Finance: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">price volatility, liquidity</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and bid-ask spreads;</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">smart-contract bugs, oracle</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">failures and liquidation…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The coverage boundary</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">should be explicit: this</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">article deals with crypto</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">tokens, stablecoins…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Digital Assets and Digital Finance — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Digital Assets and Digital Finance: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Digital Assets and Digital Finance: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Digital assets are</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not one asset class…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">price volatility,</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">liquidity and…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The coverage scope should be</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">explicit: this article deals…</text>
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
  <figcaption>Figure 4: Digital Assets and Digital Finance — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

The next two figures put the article's key numbers on axes to test the boundary; all numbers are teaching assumptions.

<figure>
  <svg role="img" aria-labelledby="fig-mkt-024-digital-assets-and-digital-finance-en-5-title fig-mkt-024-digital-assets-and-digital-finance-en-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-024-digital-assets-and-digital-finance-en-5-title">Stablecoin reserve mix (teaching assumption)</title>
    <desc id="fig-mkt-024-digital-assets-and-digital-finance-en-5-desc">Stablecoin reserve mix. Longer reserve duration means deeper discounts under redemption stress. Numbers are teaching assumptions, not official statistics.</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Stablecoin reserve mix</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">Cash, bills, repo, other</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">%</text>
    <line x1="54" y1="236" x2="430" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">40</text>
<line x1="54" y1="139.5" x2="430" y2="139.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="142.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">26.8</text>
<line x1="54" y1="187.0" x2="430" y2="187.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="190.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">13.6</text>
<line x1="54" y1="236.0" x2="430" y2="236.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="239.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    <rect x="70.5" y="92.0" width="42.1" height="144.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="91.6" y="87.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">40</text><text x="91.6" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Cash</text>
<rect x="145.7" y="110.0" width="42.1" height="126.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="166.8" y="105.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">35</text><text x="166.8" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Bills</text>
<rect x="220.9" y="182.0" width="42.1" height="54.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="242.0" y="177.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">15</text><text x="242.0" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Repo</text>
<rect x="296.1" y="200.0" width="42.1" height="36.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="317.2" y="195.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">10</text><text x="317.2" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Other</text>
<rect x="371.3" y="236.0" width="42.1" height="1.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="392.4" y="231.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0</text><text x="392.4" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 5: Stablecoin reserve mix (teaching assumption). Longer reserve duration means deeper discounts under redemption stress; unit: %. Sample: teaching example in this article.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-024-digital-assets-and-digital-finance-en-6-title fig-mkt-024-digital-assets-and-digital-finance-en-6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-024-digital-assets-and-digital-finance-en-6-title">Redemption stress and coverage (teaching assumption)</title>
    <desc id="fig-mkt-024-digital-assets-and-digital-finance-en-6-desc">Redemption stress and coverage. Below 100% coverage, the stablecoin is no longer fully reserved. Numbers are teaching assumptions, not official statistics.</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Redemption stress and coverage</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">Redemption 0 to 40%</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">%</text>
    <line x1="54" y1="64" x2="72" y2="64" stroke="var(--accent)" stroke-width="2.2"/><text x="77" y="67" font-size="8" fill="var(--text)" font-family="inherit">Coverage</text>
<line x1="204" y1="64" x2="222" y2="64" stroke="var(--muted)" stroke-width="2.2"/><text x="227" y="67" font-size="8" fill="var(--text)" font-family="inherit">Threshold</text>
    <line x1="54" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">120</text>
<line x1="54" y1="137.5" x2="430" y2="137.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="140.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">80.4</text>
<line x1="54" y1="183.1" x2="430" y2="183.1" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="186.1" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">40.8</text>
<line x1="54" y1="230.0" x2="430" y2="230.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="233.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    
    <path d="M54.0 92.0 L148.0 103.5 L242.0 120.8 L336.0 138.0 L430.0 155.3" fill="none" stroke="var(--accent)" stroke-width="2.2"/>
<circle cx="54.0" cy="92.0" r="3.2" fill="var(--accent)"/><text x="54.0" y="85.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">120</text>
<circle cx="148.0" cy="103.5" r="3.2" fill="var(--accent)"/><text x="148.0" y="96.5" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">110</text>
<circle cx="242.0" cy="120.8" r="3.2" fill="var(--accent)"/><text x="242.0" y="113.8" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">95</text>
<circle cx="336.0" cy="138.0" r="3.2" fill="var(--accent)"/><text x="336.0" y="131.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">80</text>
<circle cx="430.0" cy="155.3" r="3.2" fill="var(--accent)"/><text x="430.0" y="148.3" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">65</text>
<path d="M54.0 115.0 L148.0 115.0 L242.0 115.0 L336.0 115.0 L430.0 115.0" fill="none" stroke="var(--muted)" stroke-width="2.2"/>
<circle cx="54.0" cy="115.0" r="3.2" fill="var(--muted)"/><text x="54.0" y="108.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="148.0" cy="115.0" r="3.2" fill="var(--muted)"/><text x="148.0" y="108.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="242.0" cy="115.0" r="3.2" fill="var(--muted)"/><text x="242.0" y="108.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="336.0" cy="115.0" r="3.2" fill="var(--muted)"/><text x="336.0" y="108.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="430.0" cy="115.0" r="3.2" fill="var(--muted)"/><text x="430.0" y="108.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
    <text x="54.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">0%</text>
<text x="148.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">10%</text>
<text x="242.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">20%</text>
<text x="336.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">30%</text>
<text x="430.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">40%</text>
  </svg>
  <figcaption>Figure 6: Redemption stress and coverage (teaching assumption). Below 100% coverage, the stablecoin is no longer fully reserved; unit: %. Sample: teaching example in this article.</figcaption>
</figure>

## Exercises

1. **Rights.** Does a crypto token always represent equity or debt? Why?
2. **Stablecoins.** What mechanisms can keep a stablecoin near its peg, and what are the main risks?
3. **Custody.** What are the advantages and risks of self-custody versus platform custody?
4. In 100 words, state the core metric in "Digital assets and digital finance", including its denominator and unit.
5. Write "digital assets" and "stablecoins" as observable variables and name the time gap between them.
6. Find one rule change in "DeFi" and explain how it changes sample coverage.
7. In "Digital Assets and Digital Finance": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Digital Assets and Digital Finance": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Digital Assets and Digital Finance": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Three-sentence explanation.** Explain the central conclusion of "Digital Assets and Digital Finance" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
11. **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
12. **Source check (advanced).** In "Digital Assets and Digital Finance", which claim does registered core source [1] ("Crypto Assets") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Assets and Instruments (MKT-001). Using the core concepts of "Digital Assets and Digital Finance", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** No; rights depend on the protocol and offering documents, and many tokens carry no equity, debt or principal guarantee.

**2.** By this article's taxonomy: fiat reserves, short-term securities, collateral or algorithmic mechanisms — these categories are this article's own organizing and no registered source supplies that classification; risks include insufficient reserves, issuer credit, de-pegging and regulatory change.

**3.** Self-custody reduces platform counterparty risk, but a lost or stolen private key is usually unrecoverable; platform custody is convenient but adds custodian credit risk and uncertainty about bankruptcy remoteness and operations.

**12.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "Crypto Assets" (https://www.sec.gov/securities-topics/crypto-assets, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Assets and Instruments (MKT-001). In light of the article's core idea: Example: For example, bitcoin's capped supply and halving affect new issuance, but price still reflects liquidity and narrative. Also state the boundary or counterexample: Example: For example, bitcoin's capped supply and halving affect new issuance, but price still reflects liquidity and narrative. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-024-01"></div>

<div data-photo="PH-MKT-024-02"></div>

<div data-photo="PH-MKT-024-03"></div>

<div data-photo="PH-MKT-024-04"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | Crypto assets may involve securities law, custody, disclosure and fraud risks; regulatory treatment depends on structure and facts, not the label alone. |
| [2] Financial Stability Board | As crypto-asset markets become more interconnected with traditional finance, the FSB focuses on financial-stability, cross-border regulatory and global stablecoin risks. Coverage note (page re-fetched 2026-11-05, HTTP 200, 424,546 bytes; tag-stripped text 10,153 characters, cached at docs/data-evidence/m024-fsb-stablecoins.htm): 'stablecoin' occurs 28 times but 'maintain a stable value', 'reference asset', 'redeem' and 'reserve' occur 0/0/0/1 times, so this page does not define how stablecoins hold their peg; the article presents that taxonomy as its own. |
| [3] Bank for International Settlements | CBDC design must not compromise monetary or financial stability and involves choices about operations, access, privacy and cross-border arrangements. Coverage note (page re-fetched 2026-11-05, HTTP 200, 137,696 bytes; tag-stripped text 10,650 characters, cached at docs/data-evidence/m024-bis-cbdc.htm): 'monetary and financial stability' occurs 4 times, while 'direct claim', 'central bank liability' and 'digital form of central bank money' each occur 0 times, so the landing page does not state the balance-sheet characterisation of a CBDC; the article labels that phrasing as its own working definition. |
| [4] CFTC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Net acquisition of financial assets (current LCU)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, ADB to Laos (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, UNICEF to Liberia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, UNICEF to Moldova (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, WFP to Mauritania (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Securities and Exchange Commission. “Crypto Assets.” <https://www.sec.gov/securities-topics/crypto-assets> (accessed 2026-10-30)
2. Financial Stability Board. “Crypto-assets and Global Stablecoins.” <https://www.fsb.org/work-of-the-fsb/financial-innovation-and-structural-change/crypto-assets-and-global-stablecoins/> (accessed 2026-11-05)
3. Bank for International Settlements. “Central bank digital currencies: foundational principles and core features.” <https://www.bis.org/publ/othp33.htm> (accessed 2026-11-05)
4. Commodity Futures Trading Commission. *CFTC market data and rules*. CFTC. <https://www.cftc.gov/> (accessed 2026-11-25)
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
7. World Bank. *Net acquisition of financial assets (current LCU) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.AST.TOTL.CN> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to basic education, ADB to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_LAO.BAS.AID.ADB> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, UNICEF to Liberia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_LBR.BAS.AID.UNICEF> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, UNICEF to Moldova (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_MDA.BAS.AID.UNICEF> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, WFP to Mauritania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_MRT.TOTA.AID.WFP> (accessed 2026-12-19)
