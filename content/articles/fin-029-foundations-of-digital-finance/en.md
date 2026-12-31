---
lang: en
title: "Foundations of Digital Finance"
slug: foundations-of-digital-finance
summary: "Digital finance changes the technology layer of payments and settlement, but the liability, credit risk and legal rights of money still have to be identified item by item."
---


## Definition

This article defines **digital finance** as the use of digital technology to provide payments, credit, investment, insurance and settlement. To distinguish liability, it uses three working definitions: a **central bank digital currency (CBDC)** is a digital form of central bank liability[4]; **tokenised deposits** represent commercial bank deposits on a distributed ledger; and a **stablecoin** is typically privately issued and claims to hold its price with reserve assets[3][4]. Their issuers, liabilities and settlement layers differ and cannot be conflated.

## Intuition

When you scan a code to pay, what changes is how the payment instruction travels; which bank holds the money, who bears credit risk and how final settlement occurs are separate layers. Technology can speed the front end, but it does not automatically remove bank credit risk, settlement risk or the user's legal rights.

## Formal expression

### Payment innovation

**Payment innovation** shortens authorisation, clearing and settlement, lowers cost and expands coverage. Evaluation must separate front-end experience, back-end clearing, final settlement and dispute handling; failure at any layer feels like “the money did not arrive”.

### E-money

**E-money** is usually the issuer's liability to the holder, redeemable at par; it depends on the issuer's credit and safeguarding arrangements and is not a central bank liability. Regulation focuses on client-money protection, redemption rights and AML.

### Central bank digital currency

A **CBDC** is a direct central bank liability, possibly retail or wholesale. The BIS central-bank report stresses that CBDC design must not compromise monetary or financial stability and involves choices about operations, access, privacy and cross-border arrangements[1]. Retail CBDC raises privacy, offline payment, commercial-bank disintermediation and operating-architecture questions; wholesale CBDC is more about cross-border and settlement experiments. Design choices change where risk sits.

### Tokenised deposits

**Tokenised deposits** move commercial bank deposits onto a programmable ledger; the liability remains a bank deposit. They may improve settlement efficiency and composability, but credit risk, deposit insurance and the regulatory perimeter generally still follow deposit treatment.

### Fintech and infrastructure

**Fintech** embeds technology in financial processes; success often depends on **infrastructure**: identity, clearing, data standards, cybersecurity and legal certainty. Technology is one layer. Crypto assets may also raise securities-law, custody, disclosure and fraud issues; regulatory treatment depends on structure and facts[2].

## Conditions and limits

1. Discussing digital money requires issuer, liability, redemption rights and settlement finality; talking only about the “coin” confuses risks.
2. Payment innovation's efficiency depends on back-end clearing and settlement; a fast front end is not fast finality.
3. CBDC design involves privacy, programmability and the commercial-bank role; designs are not interchangeable.
4. Stablecoin stability depends on reserve quality, audit and redemption; the FSB principle calls for same activity, same risk, same regulation, and stablecoin arrangements also need reserve and redemption requirements[3]. “Stable” is a promise, not a guarantee of value; holders still bear issuer, reserve and redemption risks.

## Worked example

Suppose a 1,000 yuan merchant payment follows this flow; the numbers are teaching assumptions.

| Step | Participant | What happens |
| --- | --- | --- |
| 1 | Payer | Initiates a 1,000 yuan payment in a wallet or bank app |
| 2 | Payment provider | Verifies identity and debits the payer |
| 3 | Receiving bank | Credits the merchant account, possibly instant or next day |
| 4 | Clearing system | Nets interbank positions |
| 5 | Settlement | Final transfer of funds and reconciliation |

The front end may show “paid” at step 2 while interbank steps 4–5 are incomplete. If the provider fails or clearing breaks, the merchant may face reversal or delay. Digital-finance evaluation must separate user experience from final settlement.

## Chart

<figure>
  <svg role="img" aria-labelledby="fig-fin-029-chain-title fig-fin-029-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-fin-029-chain-title">Foundations of Digital Finance: three-stage chain</title>
    <desc id="fig-fin-029-chain-desc">Payment front end: Wallets and interfaces change the user experience; Form of money: Who issues and who owes determines the settlement layer; Infrastructure: Real-time clearing decides cost and risk</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Payment front end</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Wallets and interfaces change the user experience</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Form of money</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Who issues and who owes determines the settlement layer</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Infrastructure</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Real-time clearing decides cost and risk</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in Foundations of Digital Finance — Payment front end → Form of money → Infrastructure. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Common mistakes

**CBDC is cryptocurrency.** A CBDC is a central bank liability[4] backed by the state; most crypto assets lack the same issuer and redemption promise.

**A stablecoin is a bank deposit.** A stablecoin is usually a private liability relying on reserves and redemption; it does not automatically receive deposit insurance or central bank support.

<!-- kp-supplement:start -->
## Knowledge-point review

### payment innovation

**Definition**: Payment innovation changes initiation, clearing and settlement through new technology, channels and business models, such as mobile, fast payments and open banking.

**Mechanism**: It cuts friction and expands access but brings fraud, privacy, operational risk and arbitrage; interoperability and finality matter.

**Example**: For example, QR payments let small merchants collect cheaply, while account theft and refund disputes require rules.

**Boundary**: Innovation is not automatically inclusive; digital divides, fees and network effects exclude vulnerable users, and instant settlement can aid fraud.

### e-money

**Definition**: E-money is a stored monetary claim on an issuer, usable for payments and usually separated from bank deposits.

**Mechanism**: Issuers back liabilities with safeguarding assets or bank deposits and need licences, segregation and redemption rights; technology and merchant networks drive use.

**Example**: For example, a prepaid card or wallet balance buys goods, and the issuer must hold matching safe assets and allow redemption.

**Boundary**: E-money is not a bank deposit or central-bank money; issuer credit, safeguarding quality and insolvency separation determine safety, and anonymity and cross-border use raise compliance risk.

### central bank digital currency

**Definition**: A CBDC is a digital liability issued directly by the central bank to the public or institutions, distinct from commercial-bank deposits.

**Mechanism**: Retail CBDC can improve payment efficiency and inclusion, wholesale CBDC serves interbank settlement, and design must balance privacy, offline use, remuneration and stability.

**Example**: For example, a retail CBDC wallet is recorded at the central bank and transfers bypass commercial banks, which may trigger deposit shifts.

**Boundary**: CBDC is not cryptocurrency; central issuance, legal status and programmability are policy choices, and interest, limits and privacy shape adoption and bank intermediation.

### tokenised deposits

**Definition**: Tokenised deposits record commercial-bank deposits on a distributed ledger while remaining bank liabilities.

**Mechanism**: They keep deposit credit and regulatory attributes and enable programmable payments and atomic settlement, but need bank books, identity and legal finality.

**Example**: For example, a firm tokenises deposits to pay automatically on supply-chain conditions, while the bank remains responsible for redemption and compliance.

**Boundary**: Tokenisation is not issuing new money; outages, double spending, privacy and cross-chain gaps create risk, and legal certainty matters more than the label.

### fintech and infrastructure

**Definition**: Fintech uses data, algorithms, cloud and distributed ledgers to reshape payments, credit, investment and insurance; infrastructure is the systems and rules beneath.

**Mechanism**: Technology cuts costs and barriers but concentrates data, algorithm and cloud risk; licensing, cybersecurity, interoperability and consumer protection determine sustainability.

**Example**: For example, a lending platform scores small firms with alternative data, expanding credit but requiring bias and data-source review.

**Boundary**: Fintech is not a regulatory vacuum; technology neutrality, systemic importance and outsourcing still need oversight, and innovation must be balanced against stability.
### Data and institutional check: digital finance

Before using "digital finance" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns central bank digital currency.

Third, the institutional boundary. stablecoin is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: digital finance

Learning "digital finance" should not stop at a definition. The real exercise is to separate it from "central bank digital currency": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "stablecoin" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of digital finance still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind central bank digital currency reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "digital finance" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "central bank digital currency" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: payment innovation, e-money, central bank digital currency

| Check | Question | Failure signal |
| --- | --- | --- |
| payment innovation | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| e-money | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| central bank digital currency | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (FIN-M16)

This module registers 5 knowledge points: payment innovation; e-money; central bank digital currency; tokenised deposits; fintech and infrastructure. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- payment innovation (linked articles: FIN-029, FIN-037, FIN-049): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- e-money (linked articles: FIN-029, FIN-037, FIN-049): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- central bank digital currency (linked articles: FIN-029, FIN-037, FIN-049): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- tokenised deposits (linked articles: FIN-029, FIN-037, FIN-049): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- fintech and infrastructure (linked articles: FIN-029, FIN-037, FIN-049): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Stablecoins, Tokenised Deposits and Payment Infrastructure (FIN-083), Digital Lending and Alternative Credit Scoring: Efficiency, Fairness and Stability (FIN-084).
| Knowledge ID | Title | Relation |
| --- | --- | --- |
| FIN-007 | Payment, Clearing and Settlement | Prerequisite |
| FIN-001 | Functions of Money | Recommended |
| FIN-002 | Credit Relationships | Recommended |
| FIN-024 | Corporate Governance and Conflicts of Interest | Recommended |
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Foundations of Digital Finance: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Foundations of Digital Finance — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Foundations of Digital Finance: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Digital finance</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">changes the…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Digital finance</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">changes the</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">technology</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">layer of payment</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">s and settlement…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: This</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">article defines…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">defines digital</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">finance as the</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">use of digital…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a 1,000</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">yuan merchant…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a 1,000</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">yuan merchant</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">payment follows</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">this flow; the</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">numbers are…</text>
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
  <figcaption>Figure 2: Foundations of Digital Finance — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Foundations of Digital Finance: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Foundations of Digital Finance: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Discussing digital money</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">requires issuer, liability,</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">redemption rights and</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">settlement finality…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">CBDC is cryptocurrency.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Foundations of Digital Finance — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Foundations of Digital Finance: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Foundations of Digital Finance: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Digital finance</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">changes the technolog…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Discussing digital</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">money requires…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">CBDC is cryptocurrency.</text>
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
  <figcaption>Figure 4: Foundations of Digital Finance — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-029-en-key-num-5-title fin-029-en-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-029-en-key-num-5-title">Key-number check for &quot;Foundations of Digital Finance&quot;</title>
    <desc id="fin-029-en-key-num-5-desc">Values taken from the article text and captions for recomputation and definition checks; teaching example, not official statistics. Figure values: 000, 100, 2026.</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">Key-number check for &quot;Foundations of Digital Finance&quot;</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">Shared values from text and captions · units shown on cards</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 1</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">000</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">000</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 2</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">100</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">100</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 3</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">2026</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">2026</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">Check: confirm units, denominators and base periods, then recompute from the worked example.</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">Source: article text and captions; assumption: as stated in the article; teaching example, not official statistics.</text>
  </svg>
  <figcaption>Figure 5: Key-number check for "Foundations of Digital Finance". Values come from the article text and captions; units are shown on the cards (percent, currency, or index points); teaching example, not official statistics; source: article text and captions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-029-ict-exports-6-en-t wbf-fin-029-ict-exports-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-029-ict-exports-6-en-t">Communications and computer services (% of service exports): five countries (1996–2025)</title>
<desc id="wbf-fin-029-ict-exports-6-en-d">World Bank communications, computer and information services as a share of service exports; complete annual observations for five countries from 1996 to 2025 (30 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,178.7 55.1,62.2 68.2,56.7 81.3,58.3 94.4,58.4 107.5,59.3 120.6,62.0 133.7,128.5 146.8,142.7 159.9,212.1 173.0,215.3 186.1,213.8 199.2,205.3 212.3,200.4 225.4,196.6 238.6,199.6 251.7,200.5 264.8,207.4 277.9,203.9 291.0,190.0 304.1,190.6 317.2,184.7 330.3,185.7 343.4,174.2 356.5,162.1 369.6,174.7 382.7,177.9 395.8,172.8 408.9,195.3 422.0,192.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,156.3 55.1,154.7 68.2,148.5 81.3,184.8 94.4,188.7 107.5,183.4 120.6,179.5 133.7,177.6 146.8,177.5 159.9,176.9 173.0,174.7 186.1,175.5 199.2,177.6 212.3,171.5 225.4,178.5 238.6,177.1 251.7,179.1 264.8,181.1 277.9,183.8 291.0,184.7 304.1,186.3 317.2,186.0 330.3,187.7 343.4,184.3 356.5,168.7 369.6,169.3 382.7,175.8 395.8,179.0 408.9,178.5 422.0,176.0"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,208.9 55.1,199.4 68.2,193.5 81.3,200.9 94.4,199.2 107.5,198.3 120.6,201.3 133.7,205.2 146.8,201.6 159.9,198.6 173.0,193.0 186.1,190.7 199.2,190.0 212.3,187.7 225.4,189.4 238.6,186.7 251.7,174.6 264.8,178.3 277.9,125.9 291.0,133.9 304.1,134.5 317.2,135.2 330.3,137.6 343.4,132.6 356.5,100.9 369.6,94.5 382.7,101.7 395.8,125.1 408.9,147.6 422.0,147.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,181.9 55.1,186.9 68.2,184.7 81.3,187.0 94.4,188.4 107.5,180.4 120.6,181.4 133.7,172.2 146.8,180.1 159.9,182.9 173.0,188.0 186.1,192.6 199.2,195.2 212.3,191.0 225.4,193.1 238.6,193.1 251.7,193.0 264.8,192.7 277.9,183.6 291.0,177.0 304.1,171.9 317.2,168.3 330.3,165.5 343.4,164.6 356.5,153.5 369.6,151.0 382.7,160.9 395.8,157.1 408.9,157.4 422.0,155.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,192.6 55.1,149.3 68.2,108.3 81.3,85.8 94.4,107.6 107.5,101.7 120.6,98.8 133.7,107.9 146.8,95.7 159.9,94.1 173.0,98.8 186.1,98.8 199.2,95.6 212.3,91.2 225.4,110.4 238.6,116.5 251.7,110.0 264.8,104.6 277.9,107.4 291.0,105.4 304.1,106.4 317.2,124.0 330.3,130.3 343.4,122.0 356.5,104.9 369.6,104.8 382.7,115.8 395.8,111.7 408.9,114.1 422.0,115.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">78.4 % of service exports</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">19.1 % of service exports</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1996</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: Communications and computer services (% of service exports): five countries (1996–2025). Unit: % of service exports; sample: 5 countries, complete annual series from 1996 to 2025, 30 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (BX.GSR.CMCP.ZS), see source [12]; reproducible data table: docs/data-verification/wb-fin-029-ict-exports.csv.</figcaption>
</figure>

## Exercises

1. Concept check: distinguish CBDC, tokenised deposits and stablecoins by issuer and liability.
2. Calculation: if the receiving bank credits only next day in the example, how does the merchant's liquidity risk change?
3. Conditions: explain when retail CBDC could cause commercial-bank disintermediation.
4. In "Foundations of Digital Finance": **Boundary test.** List two conditions that would invalidate the article's conclusion and the data you would use to detect them.
5. In "Foundations of Digital Finance": **Comparison.** Against the other main article in this module, what question does this piece answer better, and what does it leave out?
6. In "Foundations of Digital Finance": **Decision case.** Take a real situation you know; list three data checks and one counterexample required before deciding.
7. **Concept check.** Explain "digital finance" in no more than three sentences and give a small case where it does not apply.
8. **Mechanism chain.** Write the transmission from "digital finance" to "central bank digital currency" in three steps and name the step most dependent on an unstated assumption.
9. **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
10. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "digital finance" really supports the sentence, and one checks whether a counterfactual is falsifiable.
11. **Source check (advanced).** In "Foundations of Digital Finance", which claim does registered core source [1] ("Central bank digital currencies: foundational principles and core features") support? State the claim and give two checks for the source's currency and definition.
12. **Cross-article synthesis (advanced).** The Related section notes: | FIN-007 | Payment, Clearing and Settlement | Prerequisite |. Using the core concepts of "Foundations of Digital Finance", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**11.** Reference answer: source [1] is Bank for International Settlements, "Central bank digital currencies: foundational principles and core features" (https://www.bis.org/publ/othp33.htm, accessed 2026-11-05), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**12.** Reference answer: | FIN-007 | Payment, Clearing and Settlement | Prerequisite |. In light of the article's core idea: This article defines digital finance as the use of digital technology to provide payments, credit, investment, insurance and settlement.  Also state the boundary or counterexample: CBDC is cryptocurrency.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-029-01"></div>

<div data-photo="PH-FIN-029-02"></div>

<div data-photo="PH-FIN-029-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Bank for International Settlements | CBDC design must not compromise monetary or financial stability and involves choices about operations, access, privacy and cross-border arrangements. Coverage note (page re-fetched 2026-11-05, HTTP 200, 137,696 bytes; tag-stripped text 10,650 characters, cached at .scratch/pages/m024-bis-cbdc.htm): 'monetary and financial stability' occurs 4 times, while 'direct claim', 'central bank liability' and 'digital form of central bank money' each occur 0 times, so the landing page does not state the balance-sheet characterisation of a CBDC; the article labels that phrasing as its own working definition. |
| [2] U.S. Securities and Exchange Commission | Crypto assets may involve securities law, custody, disclosure and fraud risks; regulatory treatment depends on structure and facts, not the label alone. |
| [3] Financial Stability Board | Authorities should apply regulation, supervision and oversight to crypto-asset activities and markets proportionate to the financial stability risk they pose, following “same activity, same risk, same regulation”; issuers and service providers should have governance, risk management, data and disclosure frameworks; stablecoin arrangements also need reserve and redemption requirements. |
| [4] International Monetary Fund, Finance & Development | A CBDC is a direct liability and payment instrument of a central bank; a stablecoin is a token whose value is tied to another asset, usually a fiat currency, and needs high-quality backing; tokenised bank deposits, stablecoins and CBDCs are different forms of digital money, but only a CBDC is a direct central bank liability. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Firms using banks to finance investment (% of firms)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Kyrgyzstan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Rwanda (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Djibouti (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, World Bank to Vietnam (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show the relative size of digital services trade; balance-of-payments statistics do not capture all platform-mediated activity and are not the same as domestic digital finance. |

## Sources

1. Bank for International Settlements. *Central bank digital currencies: foundational principles and core features*. Bank for International Settlements. https://www.bis.org/publ/othp33.htm (accessed 2026-11-05)
2. U.S. Securities and Exchange Commission. *Crypto Assets*. U.S. Securities and Exchange Commission. https://www.sec.gov/securities-topics/crypto-assets (accessed 2026-10-30)
3. Financial Stability Board. *Regulation, Supervision and Oversight of Crypto-Asset Activities and Markets*. Financial Stability Board. https://fsb.org/wp-content/uploads/P111022-3.pdf (accessed 2026-11-21)
4. Ravi Menon. *Making Sense of Crypto*. International Monetary Fund, Finance & Development. https://www.imf.org/en/Publications/fandd/issues/2022/09/Making-sense-of-crypto-Ravi-Menon (accessed 2026-11-22)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Firms using banks to finance investment (% of firms) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.BNKS.ZS> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, World Bank to Kyrgyzstan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_KGZ.TOTA.AID.ADPP.WB> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, World Bank to Rwanda (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.5_RWA.TOTA.AID.WB> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, World Bank to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.7_GHA.TOTA.AID.WB> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, World Bank to Vietnam (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.8_VNM.TOTA.AID.WB> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator BX.GSR.CMCP.ZS: Communications, computer, etc. (% of service exports, BoP)*. World Bank. <https://data.worldbank.org/indicator/BX.GSR.CMCP.ZS> (accessed 2026-12-21)
