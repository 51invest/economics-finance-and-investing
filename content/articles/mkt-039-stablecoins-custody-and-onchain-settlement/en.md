---
lang: en
title: "Stablecoins, Custody and On-Chain Settlement Risk"
slug: stablecoins-custody-and-onchain-settlement
summary: "A stablecoin is an issuer liability, not a bank deposit; reserves, redemption rights, custody and on-chain finality determine whether it holds its peg under stress."
---

## Definition

A **stablecoin** usually refers to a crypto token issued with a promise to redeem at 1:1 against fiat or a reference asset. Holders have a redemption claim on the issuer, not a bank deposit, and deposit insurance does not apply [1]. Reserves may include cash, short-term Treasuries, repo and commercial paper; asset quality, maturity and custody determine redemption capacity under stress. **On-chain settlement** records and confirms transfers on a distributed ledger; finality depends on consensus rules and congestion.

## Intuition

A stablecoin is a warehouse receipt: the issuer says you can redeem the token for one unit of cash at any time, but whether and how fast you can redeem depends on what is really in the warehouse. If reserves are short-term Treasuries and bank deposits, the receipt is close to cash; if they include commercial paper, long bonds or related-party loans, the receipt carries credit and maturity risk. On-chain settlement is the transfer ledger: it can move the receipt in minutes, but cannot prove the warehouse assets exist or prevent a custodian from freezing them. For a stablecoin, look at reserves first, then redemption rights, then the chain and custody.

## Mechanism

A peg is maintained by three mechanisms: sufficient reserves with verifiable disclosure, a redemption channel at par, and market-maker arbitrage in the secondary market. If reserves contain discounted or longer-duration assets, concentrated redemptions force sales at a discount, and gates or suspension clauses widen the discount. Custody risk includes bankruptcy remoteness, custodian rehypothecation and private-key management; smart-contract risk includes code bugs, admin keys and oracle errors. Irreversible on-chain transfer does not make legal title uncontestable; insolvency, sanctions and fraud can still be pursued [2][3].

## Worked example

Suppose a stablecoin issues CNY 10 billion, with reserves of CNY 6 billion in short Treasuries, CNY 3 billion in repo and CNY 1 billion in commercial paper. If commercial paper falls 10% and repo haircuts cut realisable value to CNY 2.7 billion, reserve value becomes 6 + 2.7 + 0.9 = CNY 9.6 billion, a 96% coverage ratio. If 20% of holders redeem at once, CNY 2 billion of cash is needed; if liquid assets are CNY 6 billion but a daily gate limits redemption to 5%, only CNY 0.5 billion is paid and the rest queues, while the secondary price may fall to 0.95. These are teaching assumptions and exclude fees and legal process.

## Second worked example: redemption shock and reserve gap

Suppose a stablecoin issues 100 million tokens, backed by CNY 80 million of short-term Treasuries, CNY 15 million of bank deposits and CNY 5 million of commercial paper — a book reserve ratio of 100%. If 10% of tokens, CNY 10 million, are redeemed, the issuer sells Treasuries first: a 1% haircut costs CNY 100,000. If CNY 5 million of bank deposits are frozen at the same time, only CNY 95 million of cash is available against the CNY 10 million redemption, leaving a CNY 5 million gap. If commercial paper is sold at a 10% discount in stress, the loss is CNY 500,000 and the reserve ratio falls to 99.5%. If the issuer fills the reserve with a related-party loan, the book ratio stays at 100%, but the loan is hard to liquidate and the real liquidity gap is larger. These are teaching assumptions and exclude fees and chain congestion.

## Boundary and mistakes

First, a stablecoin is not a deposit and is not deposit-insured; holders are creditors if the issuer fails. Second, an audit or attestation of reserves is not a real-time solvency guarantee; frequency and scope are limited. Third, a secondary price of 1 does not mean redemption at 1; liquidity, gates and jurisdiction matter. Fourth, irreversible on-chain transfer does not make a deal lawful or final; sanctions, fraud and lost keys still cause losses. Fifth, algorithmic stablecoins rely on arbitrage and confidence, which can turn into reflexive selling under stress.

## Failure modes

The first failure is treating '1:1 reserves' as '1:1 cash'. Reserves may be short-term Treasuries, bank deposits, commercial paper or related-party loans, with very different credit, maturity and liquidity. The second is ignoring the legal structure of redemption: the issuer may delay, limit or suspend redemptions, a custodian may freeze assets, and token holders may have no direct claim on reserves. The third is looking only at on-chain transparency, not custody and audit: address balances can be spoofed or rehypothecated, and a proof of reserves is not an audited balance sheet. The fourth is ignoring smart-contract risk: upgrade permissions, oracle manipulation, bridge exploits and key management can destroy value. The fifth is treating the 'one-unit peg' as a permanent promise; depegs usually start in the least liquid pair.

## Three checks

First, what exactly is in the reserve: cash, Treasuries, deposits, commercial paper or related-party loans, and what are the maturities and haircuts? Second, is redemption enforceable: who may redeem, what limits and delays apply, and where are the custodian and jurisdiction? Third, are the chain and custody sound: can contracts be upgraded, where do oracles come from, and are bridges and keys diversified? If these are unclear, 'stable' is a name, not a verifiable cash flow.

## Adjacent concepts and a counterexample

Stablecoins are easily confused with money funds and central-bank digital currencies. A money fund holds short-term securities, may float its NAV and is securities-regulated; CBDC is a central-bank liability with legal settlement status; a stablecoin is a private issuer liability backed by reserves and a redemption promise. The source of credit, redemption rights and regulation differ. A counterexample is 'a 100% reserve ratio is safe': reserves may include commercial paper, long bonds or related-party loans, and book value is not stress liquidation value; if reserve maturity exceeds redemption maturity, 100% can still face a liquidity gap. Another is 'on-chain transparency equals audit': address balances can be rehypothecated or controlled by a custodian, and proof of reserves is not an audited balance sheet. Compare stablecoins on reserve quality, redemption rights, custody and smart-contract risk together.

## Scope and limits

This stablecoin framework applies to issuers with disclosable reserves, executable redemption rights and auditable custody and smart contracts. If reserves include related-party loans, mature beyond redemption liabilities, or the custodian controls on-chain addresses, reserve ratios and transparency are distorted. It does not apply to treating on-chain balances as an audited statement, nor to payment use that ignores contract upgrades and key risk. Check reserve quality, redemption gates, custody and contract permissions, then recompute under discount, freeze and depeg scenarios; a peg is not deposit insurance.

Finally, the depeg scenario should include exchange freezes and custodian failure.

## Related

- MKT-024 Digital Assets and Digital Finance: adjacent main article; read it before this supplement.
- MKT-001 Assets and Instruments: adjacent main article; read it before this supplement.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source note

This article uses U.S. Securities and Exchange Commission, Financial Stability Board, Bank for International Settlements to check definitions, institutions or measurement conventions; the exact terms, numbers and dates follow the sources [1][2][3].

## What the product is: rights and cash-flow structure

A stablecoin is a transferable token backed by fiat, short-term securities or other reserves, aiming to hold a stable price. It is simultaneously a payment tool, settlement network and claim on the issuer; price stability depends on reserves, redemption rights and market trust.

Holders have a contractual right to redeem at par if the terms provide it, and rely on the issuer’s reserves and custody. The issuer controls reserve assets but is constrained by licensing, disclosure and redemption rules. On-chain custody also involves private-key control and smart-contract permissions.

| Date/condition | Cash flow | Amount | Currency | Uncertainty |
| --- | --- | ---: | --- | --- |
| Issuance | User delivers fiat, receives tokens | −100 USD, +100 tokens | USD | Reserve receipt and compliance review |
| Redemption | Burn tokens, receive fiat | −100 tokens, +100 USD | USD | Redemption thresholds and queues |
| Secondary trade | Token changes hands | At market price | USD | Depeg and liquidity |

## Participants, trading, holding and exit

Participants include issuers, reserve custodians, market makers, exchanges, wallet providers, merchants, auditors and regulators. Issuers manage reserves and redemption, custodians hold assets, market makers support secondary prices, and regulators license and supervise disclosure.

Stablecoins can be minted and redeemed in the primary market, and traded, lent or bridged in the secondary market. Holding requires watching reserve composition, redemption channels and on-chain permissions; exit can be redemption, sale or bridging.

## Costs, risks and terms and documents

Costs: Mint and redemption fees, bid-ask spread, on-chain gas, custody fees, bridge fees and compliance costs. A headline 1:1 price can still carry entry and exit costs from spreads, thresholds and waiting time.

Risks: Reserve, depeg, run, custody and private-key, smart-contract, bridge, regulatory and redemption-suspension risk. A stablecoin is not a bank deposit and is not deposit-insured.

Terms: Key documents are issuance terms, reserve disclosures, redemption policy, custody agreement, smart-contract audit and licence filings. Check reserve composition, redemption thresholds, suspension clauses, private-key permissions and jurisdiction.

## Figures in plain language

The four figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Stablecoins, Custody and On-Chain Settlement Risk: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Stablecoins, Custody and On-Chain Settlement Risk — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Stablecoins, Custody and On-Chain Settlement Risk: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A stablecoin is</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">an issuer liabili…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A stablecoin is</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">an issuer</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">liability, not</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a bank deposit;</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reserves…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">stablecoin…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">stablecoin</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">usually refers</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">to a crypto</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">token issued…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a stablec</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">oin issues CNY…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">stablecoin</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">issues CNY 10</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">billion, with</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reserves of CNY…</text>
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
  <figcaption>Figure 1: Stablecoins, Custody and On-Chain Settlement Risk — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Stablecoins, Custody and On-Chain Settlement Risk: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Stablecoins, Custody and On-Chain Settlement Risk: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, a stablecoin is not</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a deposit and is not</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">deposit-insured; holders</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">are creditors if the issuer…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, a stablecoin is not</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a deposit and is not</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">deposit-insured; holders</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">are creditors if the issuer…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 2: Stablecoins, Custody and On-Chain Settlement Risk — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Stablecoins, Custody and On-Chain Settlement Risk: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Stablecoins, Custody and On-Chain Settlement Risk: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A stablecoin is an</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">issuer liability…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, a stablecoin</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is not a deposit and…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, a stablecoin is not a</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">deposit and is not…</text>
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
  <figcaption>Figure 3: Stablecoins, Custody and On-Chain Settlement Risk — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-039-stablecoins-custody-and-onchain-settlement-example-title fig-039-stablecoins-custody-and-onchain-settlement-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-039-stablecoins-custody-and-onchain-settlement-example-title">Three-row worked example: Stablecoin: reserve value, coverage and redemption</title>
    <desc id="fig-039-stablecoins-custody-and-onchain-settlement-example-desc">Reading path: three rows give the key number, unit and worked-example condition; not market data.</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Three-row worked example</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Units as labelled; sample is the article’s teaching assumption</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reserve market value</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">9.6bn CNY</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">6.0 + 2.7 + 0.9</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reserve coverage</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">96%</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">9.6 / 10.0</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Cash needed for 20% redemption</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">2.0bn CNY</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">10bn tokens × 20%</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">A relationship illustration only; not a forecast or investment advice</text>
  </svg>
  <figcaption>Figure 4：Accounting coverage is not stress-time liquidity coverage。Units as labelled; sample is the article’s teaching assumption, not market or statistical data; it only illustrates the quantitative relationship.</figcaption>
</figure>

## Exercises

1. **Concept check:** Concept check: is a stablecoin holder's claim a deposit or a creditor claim?
2. **Calculation:** Calculation: reserves 60 + 27 + 9 = CNY 9.6 billion against CNY 10 billion issued. What is the coverage ratio?
3. **Boundary:** Boundary: why does irreversible on-chain transfer not mean final legal title?
4. In 100 words, state the core metric in "Stablecoins, custody and on-chain settlement risks", including its denominator and unit.
5. Write "Legal structure and reserves" and "Redemption, market making and depegging" as observable variables and name the time gap between them.
6. Find one rule change in "Custody, contracts and settlement finality" and explain how it changes sample coverage.
7. In "Stablecoins, Custody and On-Chain Settlement Risk": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Stablecoins, Custody and On-Chain Settlement Risk": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Stablecoins, Custody and On-Chain Settlement Risk": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "Legal structure and reserves" really supports the sentence, and one checks whether a counterfactual is falsifiable.
11. **Counterfactual arithmetic.** Choose one key parameter in "Stablecoins, Custody and On-Chain Settlement Risk", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Source check (advanced).** In "Stablecoins, Custody and On-Chain Settlement Risk", which claim does registered core source [1] ("Crypto Assets") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: MKT-024 Digital Assets and Digital Finance: adjacent main article; read it before this supplement. Using the core concepts of "Stablecoins, Custody and On-Chain Settlement Risk", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** It is a redemption claim or creditor claim on the issuer, not a bank deposit, and deposit insurance does not apply.

**2.** 9.6/10 = 96%.

**3.** Insolvency, sanctions, fraud, custodian and private-key problems can still reverse or challenge ownership; ledger entry is not legal title.

**12.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "Crypto Assets" (https://www.sec.gov/securities-topics/crypto-assets, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: MKT-024 Digital Assets and Digital Finance: adjacent main article; read it before this supplement. In light of the article's core idea: A stablecoin usually refers to a crypto token issued with a promise to redeem at 1:1 against fiat or a reference asset.  Also state the boundary or counterexample: A stablecoin usually refers to a crypto token issued with a promise to redeem at 1:1 against fiat or a reference asset.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-039-01"></div>

<div data-photo="PH-MKT-039-02"></div>

<div data-photo="PH-MKT-039-03"></div>

<div data-photo="PH-MKT-039-04"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Stablecoins, Custody and On-Chain Settlement Risk"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [2] Financial Stability Board | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Stablecoins, Custody and On-Chain Settlement Risk"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] Bank for International Settlements | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Stablecoins, Custody and On-Chain Settlement Risk"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] CFTC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Making the Grade Scores in Ghana, P3, Literacy in English, Zero score” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Making the Grade Scores in Ghana, P5, Literacy in English, Zero score” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Making the Grade Scores in Ghana, P3, Numeracy, Correct Additions (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Making the Grade Scores in Ghana, P5, Numeracy, Correct Additions (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Securities and Exchange Commission. *Crypto Assets*. U.S. Securities and Exchange Commission. U.S. public information; copying and further distribution allowed. <https://www.sec.gov/securities-topics/crypto-assets> (accessed 2026-10-30)
2. Financial Stability Board. *Crypto-assets and Global Stablecoins*. Financial Stability Board. FSB terms; linked summary only. <https://www.fsb.org/work-of-the-fsb/financial-innovation-and-structural-change/crypto-assets-and-global-stablecoins/> (accessed 2026-11-05)
3. Bank for International Settlements. *Central bank digital currencies: foundational principles and core features*. Bank for International Settlements. BIS terms: non-commercial download, display and redistribution allowed with attribution. <https://www.bis.org/publ/othp33.htm> (accessed 2026-11-05)
4. Commodity Futures Trading Commission. *CFTC market data and rules*. CFTC. <https://www.cftc.gov/> (accessed 2026-11-25)
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
7. World Bank. *Making the Grade Scores in Ghana, P3, Literacy in English, Zero score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.19_GHA.LITERACY.P3.ZERO> (accessed 2026-12-19)
8. World Bank. *Making the Grade Scores in Ghana, P5, Literacy in English, Zero score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.20_GHA.LITERACY.P5.ZERO> (accessed 2026-12-19)
9. World Bank. *Making the Grade Scores in Ghana, P3, Numeracy, Correct Additions (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.21_GHA.NUMERACY.P3.ADDITIO> (accessed 2026-12-19)
10. World Bank. *Making the Grade Scores in Ghana, P5, Numeracy, Correct Additions (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.22_GHA.NUMERACY.P5.ADDITIO> (accessed 2026-12-19)
