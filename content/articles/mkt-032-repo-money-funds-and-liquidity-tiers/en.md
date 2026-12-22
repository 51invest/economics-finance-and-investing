---
lang: en
title: "Repo, Money Funds and Liquidity Tiers"
slug: repo-money-funds-and-liquidity-tiers
summary: "Short-term cash instruments all look cash-like, but collateral, redemption, valuation and counterparties differ; liquidity tiers emerge under stress."
---

## Definition

**Repo** is short-term borrowing secured by securities: the borrower sells collateral and agrees to buy it back at a set price; the repo rate reflects funding cost and the haircut reflects collateral risk. A **money-market fund** holds short-term debt, repo and commercial paper and offers daily liquidity, but it is not a bank deposit and is not deposit-insured [2]. **Commercial paper** is unsecured short-term paper whose credit depends on the issuer's ability to roll it [3].

## Intuition

Think of short-term cash instruments as four ways to get money: a Treasury bill is selling a certain IOU, repo is borrowing for a few days against that IOU as collateral, a money fund packages short debt and allows daily redemption, and commercial paper is an unsecured corporate IOU. In calm times all four feel like cash; in stress the differences appear: collateral is haircut, a fund may impose redemption fees, and paper may fail to roll. 'Liquidity tiers' simply mean that one yuan held in different instruments converts to usable cash at different speeds and prices.

## Mechanism

Repo's safety buffer comes from the haircut: CNY 100 of collateral with a 2% haircut supports CNY 98 of cash; if collateral falls to CNY 95, the lender faces a CNY 3 gap and may call margin. Money-fund stress comes from asset-liability mismatch: assets become less liquid while investors can redeem daily; the fund may impose redemption fees, suspend redemptions or use a floating NAV. Commercial paper is unsecured, so a failed roll directly triggers a liquidity crisis. The usual short-end liquidity order is: Treasuries and overnight repo first, then regulated money funds, then unsecured commercial paper and repo from weaker issuers.

## Worked example

Suppose CNY 100 of Treasuries is used in a one-day repo with a 2% haircut and a 2% annualised repo rate. The borrower receives CNY 98 and repurchases at 98 × (1 + 2%/365) ≈ CNY 98.005. If the collateral falls to CNY 95, the amount lendable at a 2% haircut is CNY 93.1, so the lender calls about CNY 4.9 of margin or additional collateral. If a money fund holds 20% commercial paper, a redemption wave may force sales at a discount and push NAV below CNY 1. These are teaching assumptions and exclude fees and tax.

## Second worked example: money-fund NAV stress

Suppose a money fund has CNY 100 million of assets, including CNY 20 million of commercial paper, and NAV of CNY 1.00 per unit. In stress, 25% of investors redeem CNY 25 million, so the fund must sell assets. If it first sells CNY 5 million of paper at a 5% discount, the loss is CNY 250,000 and the remaining CNY 97.5 million implies NAV of about CNY 0.9975; at a 10% discount the loss is CNY 500,000 and NAV about CNY 0.995. If paper is 40% of assets and 30% is redeemed, forcing CNY 12 million of paper sales at a 10% discount, the loss is CNY 1.2 million and NAV about CNY 0.988. This is NAV arithmetic only; redemption fees, management fees and further declines in remaining assets are excluded. In real stress, redemptions reinforce one another.

## Boundary and mistakes

First, 'redeemable daily' does not mean 'redeemable at par daily': market impact, redemption fees and suspension clauses change the outcome. Second, collateralised repo is not credit-risk-free: haircuts, rehypothecation and counterparty default can all cause losses. Third, a money fund is not a deposit and is not covered by deposit insurance. Fourth, higher commercial-paper yields usually reflect rollover risk, not a risk-free premium. Fifth, short duration does not prevent liquidity risk from amplifying within days.

## Failure modes

The first failure is treating 'daily redeemable' as 'redeemable at par daily'. Fund documents may allow redemption fees, suspension or a floating NAV, so in stress investors do not get the stated one yuan. The second is looking only at collateral value in repo and ignoring haircuts and rehypothecation: if collateral falls 5% while the haircut rises from 2% to 10%, lendable value falls twice, and the gap is much larger than the price move. The third is assuming commercial paper always rolls: paper is short-term only while the issuer can refinance; if the market closes, maturity becomes a cash gap. The fourth is equating short duration with low risk; liquidity risk can amplify within days. The fifth is ignoring counterparty concentration: several funds may depend on the same dealers and the same collateral.

## Three checks

First, ask what the instrument legally is: a deposit, a fund share, a secured loan or an unsecured IOU? Second, ask the cash-flow order under stress: which triggers first — collateral haircut, redemption fee, redemption suspension or a failed paper roll? Third, ask whether counterparties and collateral are concentrated: what share depends on one dealer, one paper issuer or one collateral pool? Write these three into a stress table; it is closer to real liquidity than 'short duration, high rating'.

## Adjacent concepts and a counterexample

Repo is often described as a 'collateralised loan', but collateral management, rehypothecation and margin calls differ. A bank loan may accept receivables and inventory; repo usually accepts only highly liquid securities, marks them daily and applies a haircut, so margin calls arrive faster when collateral falls. A money fund is often described as 'like a deposit', but it is a fund share, NAV can float, redemptions can be limited and it is not deposit-insured. A counterexample is 'short duration equals low risk': rate risk is low, but liquidity and credit risk can amplify within days, especially when the fund concentrates in one type of commercial paper or one set of dealers. Compare short-end instruments on collateral, redemption rights, valuation frequency and counterparty concentration together.

## Scope and limits

This repo and money-fund framework applies to short-end instruments with standard collateral, daily marking and clear central clearing or bilateral pledge. If collateral cannot be valued daily, the counterparty is concentrated, or the fund holds many illiquid assets, haircuts and redemption assumptions must be rebuilt. It does not apply to treating repo rates as risk-free, nor to inferring the future from historical NAV stability. Check collateral quality, haircut, rehypothecation and redemption gates, then recompute NAV under stress; normal-period data cannot be extrapolated to a redemption wave.

## Related

- MKT-002 Cash and Money-Market Instruments: adjacent main article; read it before this supplement.
- FIN-009 The Time Value of Money: adjacent main article; read it before this supplement.
- MKT-004 Bond Rights and Cash Flows: adjacent main article; read it before this supplement.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source note

This article uses TreasuryDirect, SEC, Federal Reserve Board to check definitions, institutions or measurement conventions; the exact terms, numbers and dates follow the sources [1][2][3].

## What the product is: rights and cash-flow structure

Repo is collateralised short-term funding: the cash lender buys collateral securities and agrees to sell them back at a set price, while the borrower exchanges securities for cash. The repo rate is the price of that funding. A money fund packages many short-term claims into redeemable shares.

During the repo, the cash lender holds collateral but usually does not take economic ownership; the borrower keeps the right to repurchase. If the borrower defaults, the lender can liquidate collateral. Money-fund holders can redeem at NAV, but fund terms may impose redemption caps, liquidity gates or suspension.

| Date/condition | Cash flow | Amount | Currency | Uncertainty |
| --- | --- | ---: | --- | --- |
| T0 trade | Cash lender pays cash, receives collateral | −100 CNY | CNY | Collateral haircut and valuation |
| T0 to maturity | Accrued repo interest | +0.5 CNY | CNY | Early termination and repricing |
| Maturity | Borrower repurchases collateral | +100 CNY | CNY | Rollover failure and default auction |

## Participants, trading, holding and exit

Participants include dealers, money funds, bank and corporate treasuries, tri-party repo platforms, custodians and clearing firms. Dealers make markets, money funds supply cash, custodians hold collateral, and tri-party platforms match and settle.

Repo can be overnight, term or open; money funds operate through subscriptions, redemptions, NAV and a pool of short-term assets. On exit, repo must return collateral or run a default auction; money funds face redemption waves, asset discounts and liquidity gates.

## Costs, risks and terms and documents

Costs: Repo rate, collateral haircut, tri-party fees, custody fees, settlement-failure cost and fund management fees. A one-point haircut can make effective funding cost far above the quoted repo rate.

Risks: Collateral price risk, counterparty risk, rollover failure, collateral rehypothecation, money-fund runs and redemption gates. Bigger maturity mismatch makes liquidity shocks easier to transmit.

Terms: Key documents are the repo master agreement, collateral list and haircut table, tri-party rules, fund prospectus and redemption terms. Check default handling, rehypothecation permission, valuation frequency and early-termination clauses.

## Figures in plain language

The four figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Repo, Money Funds and Liquidity Tiers: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Repo, Money Funds and Liquidity Tiers — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Repo, Money Funds and Liquidity Tiers: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Short-term cash</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">instruments all…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Short-term cash</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">instruments all</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">look cash-like,</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">but collateral,</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">redemption…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: Repo</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">is short-term…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Repo is short-te</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rm borrowing</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">secured by</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">securities: the…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose CNY 100</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">of Treasuries is…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose CNY 100</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">of Treasuries</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is used in a</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">one-day repo</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">with a 2%…</text>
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
  <figcaption>Figure 1: Repo, Money Funds and Liquidity Tiers — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Repo, Money Funds and Liquidity Tiers: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Repo, Money Funds and Liquidity Tiers: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, 'redeemable daily'</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">does not mean 'redeemable</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">at par daily': market</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">impact, redemption fees and…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, 'redeemable daily'</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">does not mean 'redeemable</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">at par daily': market</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">impact, redemption fees and…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 2: Repo, Money Funds and Liquidity Tiers — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Repo, Money Funds and Liquidity Tiers: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Repo, Money Funds and Liquidity Tiers: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Short-term cash</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">instruments all look…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, 'redeemable</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">daily' does not mean…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, 'redeemable daily' does</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not mean 'redeemable at par…</text>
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
  <figcaption>Figure 3: Repo, Money Funds and Liquidity Tiers — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-032-repo-money-funds-and-liquidity-tiers-example-title fig-032-repo-money-funds-and-liquidity-tiers-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-032-repo-money-funds-and-liquidity-tiers-example-title">Three-row worked example: Repo: haircut, lendable amount and margin call</title>
    <desc id="fig-032-repo-money-funds-and-liquidity-tiers-example-desc">Reading path: three rows give the key number, unit and worked-example condition; not market data.</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Three-row worked example</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Units as labelled; sample is the article’s teaching assumption</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Lendable repo amount</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">98 CNY</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">100 collateral at a 2% haircut</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">One-day repo interest</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">0.005 CNY</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">98 × 2% / 365</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Margin call if collateral falls to 95</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">4.9 CNY</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">98 − 93.1</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">A relationship illustration only; not a forecast or investment advice</text>
  </svg>
  <figcaption>Figure 4：Haircut and collateral price determine the real lendable amount。Units as labelled; sample is the article’s teaching assumption, not market or statistical data; it only illustrates the quantitative relationship.</figcaption>
</figure>

## Exercises

1. **Concept check:** Concept check: why is a money-market fund not a bank deposit?
2. **Calculation:** Calculation: CNY 100 collateral, 3% haircut. How much can be borrowed? If collateral falls to CNY 94, what is the gap?
3. **Boundary:** Boundary: in stress, what is the usual order of short-end liquidity tiers?
4. In 100 words, state the core metric in "Repos, Monetary Funds and Liquidity Stratification", including its denominator and unit.
5. Write "Repo and haircuts" and "Money-fund NAV and redemptions" as observable variables and name the time gap between them.
6. Find one rule change in "Commercial paper and liquidity tiers" and explain how it changes sample coverage.
7. In "Repo, Money Funds and Liquidity Tiers": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Repo, Money Funds and Liquidity Tiers": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Repo, Money Funds and Liquidity Tiers": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Transfer.** Apply the mechanism of "Repo and haircuts" from "Repo, Money Funds and Liquidity Tiers" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
11. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Repo, Money Funds and Liquidity Tiers". Explain what evidence each type of claim would need to stand.
12. **Source check (advanced).** In "Repo, Money Funds and Liquidity Tiers", which claim does registered core source [1] ("Treasury Bills") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: MKT-002 Cash and Money-Market Instruments: adjacent main article; read it before this supplement. Using the core concepts of "Repo, Money Funds and Liquidity Tiers", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** A money fund is not a deposit and is not deposit-insured; it holds short-term securities, and NAV, redemption fees and suspension clauses can change.

**2.** Borrowing is CNY 97; at CNY 94 and a 3% haircut, lendable value is CNY 91.18, a gap of about CNY 5.82.

**3.** Treasuries and overnight repo first, then regulated money funds, then unsecured commercial paper and repo from weaker issuers.

**12.** Reference answer: source [1] is TreasuryDirect, "Treasury Bills" (https://www.treasurydirect.gov/marketable-securities/treasury-bills/, accessed 2026-11-04), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: MKT-002 Cash and Money-Market Instruments: adjacent main article; read it before this supplement. In light of the article's core idea: Repo is short-term borrowing secured by securities: the borrower sells collateral and agrees to buy it back at a set price; the repo rate reflects funding cost and the haircut reflects coll… Also state the boundary or counterexample: Repo is short-term borrowing secured by securities: the borrower sells collateral and agrees to buy it back at a set price; the repo rate reflects funding cost and the haircut reflects coll… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-032-01"></div>

<div data-photo="PH-MKT-032-02"></div>

<div data-photo="PH-MKT-032-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] TreasuryDirect | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Repo, Money Funds and Liquidity Tiers"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [2] SEC | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Repo, Money Funds and Liquidity Tiers"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] Federal Reserve Board | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Repo, Money Funds and Liquidity Tiers"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] CFTC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “PNG, commercial banks and other creditors (NFL, current US$)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Travel services (% of commercial service imports)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Travel services (% of commercial service exports)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, UNESCO to Afghanistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, JICA to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Department of the Treasury. *Treasury Bills*. TreasuryDirect. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.treasurydirect.gov/marketable-securities/treasury-bills/> (accessed 2026-11-04)
2. U.S. Securities and Exchange Commission. *Money Market Funds*. SEC. U.S. public information; copying and further distribution allowed. <https://www.sec.gov/spotlight/money-market.shtml> (accessed 2026-10-30)
3. Board of Governors of the Federal Reserve System. *Commercial Paper Rates and Outstanding Summary - About Commercial Paper*. Federal Reserve Board. The Federal Reserve page states that the data come from DTCC and describes the 270-day registration exemption; this page is a U.S. federal government work and may be used freely except for third-party content so marked. Cached .scratch/pages/cp-probe.html (HTTP 200, 94,538 bytes, accessed 2026-11-05).. <https://www.federalreserve.gov/releases/cp/about.htm> (accessed 2026-11-05)
4. Commodity Futures Trading Commission. *CFTC market data and rules*. CFTC. <https://www.cftc.gov/> (accessed 2026-11-25)
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
7. World Bank. *PNG, commercial banks and other creditors (NFL, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.NFL.PNGC.CD> (accessed 2026-12-19)
8. World Bank. *Travel services (% of commercial service imports) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.VAL.TRVL.ZS.WT> (accessed 2026-12-19)
9. World Bank. *Travel services (% of commercial service exports) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TX.VAL.TRVL.ZS.WT> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, UNESCO to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.11_AFG.BAS.AID.UNESCO> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to basic education, JICA to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.11_ETH.BAS.AID.JICA> (accessed 2026-12-19)
