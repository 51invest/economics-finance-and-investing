---
lang: en
title: Payment, Clearing and Settlement
slug: payment-clearing-and-settlement
summary: Payment starts a transfer of value, clearing reconciles instructions and calculates what participants owe, and settlement completes the transfer with central bank money or eligible assets; netting saves liquidity but concentrates credit and liquidity risk in the clearing arrangement.
---


## Definition

Payment is the transfer of value from payer to payee. Clearing is the pre-settlement process of transmitting, reconciling and confirming instructions, calculating amounts due between participants and establishing final positions for settlement [1]. Settlement is the actual transfer of funds or securities using central bank money or eligible assets to discharge obligations; completed settlement reaches settlement finality: it is irrevocable and unconditional [1].

## Intuition

Amounts below are in yuan (assumed CNY; teaching assumptions). A owes B 100 yuan, B owes C 90 yuan, and C owes A 70 yuan. Gross payments total 260 yuan; after multilateral netting A pays 30 yuan, B receives 10 yuan and C receives 20 yuan, so only 30 yuan has to be settled. Clearing computes the net positions; settlement moves the money. Netting offsets receivables against payables and cuts both the number and the value of payments to be settled, which saves liquidity but concentrates credit and liquidity risk in the clearing and settlement arrangement and in participants' credit [1].

## Formal expression

Table 1: Receivables, payables and net positions in a three-party example (units: yuan, assumed CNY; teaching assumptions)

| Participant | Receivable | Payable | Net position |
| --- | ---: | ---: | ---: |
| A | 70 | 100 | -30 |
| B | 100 | 90 | +10 |
| C | 90 | 70 | +20 |
| **Total** | **260** | **260** | **0** |

Net positions equal receivables minus payables and sum to zero across participants. Gross payments are 260 yuan, net debits total 30 yuan, and the funds needed to settle fall by 230 yuan, or `230 ÷ 260 ≈ 88.5%`.

Payment systems usually settle in one of two ways. Real-time gross settlement (RTGS) settles each payment individually, in full, in real time, and needs intraday liquidity. Deferred net settlement (DNS) settles net amounts at the end of a predefined settlement cycle, often at end of day or in several intraday batches, which saves liquidity but defers settlement and concentrates credit and liquidity risk at that point [1]. PFMI words the classification verbatim: "Payment systems can be categorised generally into real-time gross settlement (RTGS) systems, deferred (or designated-time) net settlement (DNS) systems" (a third hybrid category follows), and defines the first verbatim as "RTGS is the real-time settlement of payments, transfer instructions, or other obligations individually on a transaction-by-transaction basis."; the risk side is also quoted verbatim: "Multiple-batch settlement based on a DNS mechanism, for example, may expose participants to settlement risks for the period during which settlement is deferred." [1]

## Conditions and limits

1. **Netting depends on law.** A netting or set-off arrangement must remain enforceable when a participant becomes insolvent; otherwise courts or liquidators can challenge the net positions and participants fall back on gross obligations [1]. Cross-border netting may not be recognized everywhere. What netting buys is also stated verbatim: "netting reduces the number and value of deliveries and payments needed to settle a given set of trades, thereby reducing liquidity risks and transaction costs" [1].
2. **Finality depends on law and rules.** Principle 8 requires verbatim: "An FMI should provide clear and certain final settlement, at a minimum by the end of the value date. Where necessary or preferable, an FMI should provide final settlement intraday or in real time." and its explanatory note defines verbatim that "Final settlement is defined as the irrevocable and unconditional transfer of an asset or financial instrument, or the discharge of an obligation by the FMI or its participants in accordance with the terms of the underlying contract." together with "The value date is the day on which the payment, transfer instruction, or other obligation is due and the associated funds and securities are typically available to the receiving participant." [1]; RTGS is usually final payment by payment, DNS only at the agreed settlement point; receipt of funds and authorization are not settlement, because the same text states verbatim that "A payment is final at the point in time when it becomes irrevocable and unconditional. This precise moment typically depends on the underlying legal regime and the rules of the payment system itself." [1]
3. **Securities and FX use special arrangements.** Securities use delivery versus payment (DvP), where the final transfer of securities and of funds are conditioned on each other, which eliminates principal risk; FX uses payment versus payment (PvP), where the final transfer of a payment in one currency occurs if and only if the final transfer in another currency takes place, which addresses cross-currency and cross-time-zone mismatches [1].
4. **Liquidity and default arrangements differ.** RTGS needs intraday liquidity and collateral; DNS concentrates exposures at the settlement point and needs pre-agreed default handling and loss-sharing arrangements [1].
5. **Coverage differs.** Fedwire is an RTGS for depository institutions whose transfers are immediate, final and irrevocable once processed [2]; the Eurosystem's T2 is an RTGS, T2S settles securities and TIPS settles instant payments in central bank money [3]. Cross-border payments also involve correspondents, time zones and compliance.

## Example and calculation

Using Table 1 (teaching assumptions, amounts in yuan): if A must pay B 100 before receiving C's 70, A's intraday liquidity need under RTGS is 100, not the net 30; at the end of the settlement cycle A's net position is still -30. If C defaults before paying, the outcome depends on the settlement mode. Under RTGS, A has already settled its 100 payment to B and simply loses the 70 receivable from C, so the loss is its 70 exposure to C. Under DNS, the netting can be revoked and positions recalculated, so A settles the gross 100 it owes B — 70 more than the net 30 it expected — and again does not receive the 70 from C.

## Figure

Table 2: Division of labor among payment, clearing and settlement (teaching schematic)

| Stage | What happens | Key risk or condition |
| --- | --- | --- |
| Payment instruction | Initiated and transmitted | Fraud, operational error |
| Clearing | Instructions reconciled, net amounts calculated | Counterparty credit, enforceability of netting |
| Settlement | Funds transferred or DvP completed | Liquidity, settlement failure |

Table 2 is a process schematic, not a specific system; access, hours and guarantees differ.

<figure>
  <svg role="img" aria-labelledby="fig-net-title fig-net-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-net-title">Net positions after multilateral netting</title>
    <desc id="fig-net-desc">Bars measured from a zero line at two pixels per unit. Participant A is owed 70 and owes 100, a net of minus 30 drawn 60 pixels downward; B is owed 100 and owes 90, a net of plus 10 drawn 20 pixels upward; C is owed 90 and owes 70, a net of plus 20 drawn 40 pixels upward. The three nets sum to zero.</desc>
    <line x1="60" y1="110" x2="380" y2="110" stroke="var(--border)" stroke-width="2"></line>
    <rect x="100" y="110" width="56" height="60" fill="var(--gold)" opacity="0.9"></rect>
    <rect x="190" y="90" width="56" height="20" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="280" y="70" width="56" height="40" fill="var(--accent)" opacity="0.7"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Net amount (same unit as the table, zero line, 2 px per unit)</text>
      <text x="102" y="184">A −30 (owed 70 / owes 100)</text>
      <text x="196" y="84">B +10</text>
      <text x="286" y="64">C +20</text>
      <text x="192" y="146">owed 100 / owes 90</text>
      <text x="282" y="130">owed 90 / owes 70</text>
      <text x="60" y="200">nets sum to 0; gross receivables and payables are both 260</text>
    </g>
  </svg>
  <figcaption>Figure 1: positions after netting three participants (zero-line basis, two pixels per unit): A owes a net 30, B is owed 10, C is owed 20, summing to zero, so settlement moves net amounts rather than the gross 260 in each direction. Amounts use the table's own unit and are teaching assumptions; whether netting is legally enforceable depends on the clearing and settlement arrangement.</figcaption>
</figure>

## Common mistakes

- **A completed payment is a completed settlement.** Authorization and "sent" status may be unsettled; only an irrevocable and unconditional final transfer discharges the debt, and that moment is set by the legal regime and the system's rules [1].
- **Clearing equals settlement.** Clearing calculates obligations, settlement transfers value; different institutions may perform each.
- **Netting is always safer.** It saves liquidity but concentrates risk at the settlement point; RTGS reduces delay but needs more intraday funds.
- **Central bank systems have no risk.** Central bank money has no domestic credit risk, but operational, liquidity and legal risks remain.

<!-- kp-supplement:start -->
## Knowledge-point review

### payment instruction

**Definition**: A payment instruction authorises a bank or payment provider to debit an account, specifying amount, payee and conditions.

**Mechanism**: It passes authentication, balance or limit checks and fraud screening before clearing; error, duplicate and revocation rules shape final risk.

**Example**: For example, a corporate online payment is checked against signatures, limits and sanctions lists before processing.

**Boundary**: An instruction is not completion; delays, returns, freezes and fraud can stop it, and authorisation must be separated from execution.

### clearing

**Definition**: Clearing calculates participants' obligations, matches instructions and prepares settlement after a payment or securities trade.

**Mechanism**: It uses netting or gross methods, central counterparties and margin to manage counterparty risk; membership, collateral and default rules shape efficiency.

**Example**: For example, banks net thousands of daily transfers and settle only the net difference, reducing funding needs.

**Boundary**: Clearing is not settlement; netting saves liquidity but accumulates counterparty risk, and central clearing reduces contagion yet can create systemic nodes.

### settlement

**Definition**: Settlement is the actual transfer of funds or securities that discharges cleared obligations and produces final legal effect.

**Mechanism**: Timing, finality and irrevocability determine credit risk; central-bank money, commercial-bank money and securities depositories are main channels.

**Example**: For example, a securities trade uses delivery-versus-payment so the buyer pays and receives the security simultaneously.

**Boundary**: Settlement is not clearing; delayed settlement, intraday overdrafts and legal uncertainty create Herstatt risk, and cross-border settlement faces time-zone and legal gaps.

### finality

**Definition**: Finality means a completed payment or securities transfer is irrevocable and legally recognised.

**Mechanism**: It depends on settlement-system rules, insolvency law and timing; real-time gross systems finalise each item, while net systems may finalise at day-end.

**Example**: For example, once a large-value transfer settles, the receiving bank can use the funds and the payer cannot unilaterally reverse it.

**Boundary**: Finality is not a technical acknowledgement; outages, fraud, insolvency clawbacks and cross-border conflicts can challenge it, and delayed finality widens exposure.

### securities settlement

**Definition**: Securities settlement transfers ownership and payment together or in an agreed sequence, usually through a central depository and delivery-versus-payment.

**Mechanism**: DVP reduces principal risk, while net settlement saves liquidity but adds replacement risk; cycle length, fail handling and collateral matter.

**Example**: For example, a stock trade settles T+2, with buyer funds and seller securities exchanged in the depository.

**Boundary**: Settlement is not trade execution; a completed trade can fail to settle, and fails, short positions and cross-border custody gaps create default and contagion.

### custody and asset segregation

**Definition**: Custody safekeeps securities, records ownership and handles corporate actions; asset segregation separates client assets from the institution's own assets.

**Mechanism**: Segregation protects clients if the institution fails, and independent custody, reconciliation and audit improve verifiability.

**Example**: For example, a fund keeps securities at an independent custodian, and the manager can trade but cannot divert the assets.

**Boundary**: Segregation is not absolute safety; sub-custody, cross-border law, collateral reuse and fraud can pierce it, and nominee structures may hide risk.
### Data and institutional check: payment

Before using "payment" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns clearing.

Third, the institutional boundary. settlement is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: payment

Learning "payment" should not stop at a definition. The real exercise is to separate it from "clearing": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "settlement" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of payment still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind clearing reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "payment" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "clearing" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: payment instruction, clearing, settlement

| Check | Question | Failure signal |
| --- | --- | --- |
| payment instruction | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| clearing | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| settlement | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (FIN-M05)

This module registers 6 knowledge points: payment instruction; clearing; settlement; finality; securities settlement; custody and asset segregation. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- payment instruction (linked articles: FIN-007, FIN-008): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- clearing (linked articles: FIN-007, FIN-008): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- settlement (linked articles: FIN-007, FIN-008): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- finality (linked articles: FIN-007, FIN-008): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- securities settlement (linked articles: FIN-007, FIN-008): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- custody and asset segregation (linked articles: FIN-007, FIN-008): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: T+1 and intraday liquidity: chain ledger of settlement cycle (FIN-053), The US move to T+1 in 2024: the chain reaction of a shorter settlement cycle (FIN-056), Payment Clearing, Settlement Lags and Intraday Liquidity (FIN-088).
- Prerequisite: Credit Relationships (FIN-002).
- Related: Bank Balance Sheets (FIN-003); Central Bank Balance Sheets (FIN-005); Reserves and Liquidity (FIN-006); Cash and Money-Market Instruments (MKT-002).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Payment, Clearing and Settlement: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Payment, Clearing and Settlement — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Payment, Clearing and Settlement: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Payment starts a</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">transfer of…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Payment starts</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a transfer of</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">value, clearing</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reconciles</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">instructions…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Payment is the…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Payment is the</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">transfer of</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">value from</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">payer to payee.…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Example and calculation</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Using Table 1</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">(teaching assumpt…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Using Table 1</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">(teaching</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">assumptions,</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">amounts in</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">yuan): if A…</text>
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
  <figcaption>Figure 2: Payment, Clearing and Settlement — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Payment, Clearing and Settlement: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Payment, Clearing and Settlement: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Netting depends on law.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A completed payment is a</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">completed settlement.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Payment, Clearing and Settlement — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Payment, Clearing and Settlement: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Payment, Clearing and Settlement: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Payment starts a</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">transfer of value…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Netting depends on</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">law.…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A completed payment is a</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">completed settlement.…</text>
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
  <figcaption>Figure 4: Payment, Clearing and Settlement — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Concept check.** At which stage does multilateral netting occur? A. Payment instruction; B. Clearing; C. Settlement; D. Custody.
2. **Calculation.** A pays B 120 yuan, B pays C 80 yuan, C pays A 50 yuan. What are the net positions, and how much less funding is needed than gross (all amounts in yuan)?
3. **Conditions.** A system settles net amounts at end of day and participants send instructions in the morning. What risk does the payee face before end of day?
4. In 100 words, state the core metric in "Payment, Clearing and Settlement", including its denominator and unit.
5. Write "payment" and "clearing" as observable variables and name the time gap between them.
6. Find one rule change in "settlement" and explain how it changes sample coverage.
7. In "Payment, Clearing and Settlement": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Payment, Clearing and Settlement": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Payment, Clearing and Settlement": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Counterfactual arithmetic.** Choose one key parameter in "Payment, Clearing and Settlement", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
11. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "payment".
12. **Source check (advanced).** In "Payment, Clearing and Settlement", which claim does registered core source [1] ("Principles for financial market infrastructures") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: Credit Relationships (FIN-002). Using the core concepts of "Payment, Clearing and Settlement", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** B. Clearing reconciles instructions and calculates net amounts; settlement moves the funds.

**2.** A: 50 - 120 = -70; B: 120 - 80 = +40; C: 80 - 50 = +30 (yuan). Gross is 250 yuan, net debits total 70 yuan, so 180 yuan less is needed, a `180 ÷ 250 = 72%` reduction.

**3.** Intraday liquidity and credit risk: funds are usable only at end of day; if a payer defaults, net settlement may fail or be recalculated, with guarantees and loss sharing determining the loss.

**12.** Reference answer: source [1] is Bank for International Settlements, "Principles for financial market infrastructures" (https://www.bis.org/cpmi/publ/d101.htm, accessed 2026-11-03), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Prerequisite: Credit Relationships (FIN-002). In light of the article's core idea: Payment is the transfer of value from payer to payee.  Also state the boundary or counterexample: A completed payment is a completed settlement.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-007-01"></div>

<div data-photo="PH-FIN-007-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Bank for International Settlements | Four claims in this article are now carried verbatim by the PFMI text (Principle 8 and its explanatory note, the Institutional designs section, the netting passage, and the exchange-of-value paragraph of Principle 12): settlement finality "An FMI should provide clear and certain final settlement, at a minimum by the end of the value date. Where necessary or preferable, an FMI should provide final settlement intraday or in real time." and "Final settlement is defined as the irrevocable and unconditional transfer of an asset or financial instrument, or the discharge of an obligation by the FMI or its participants in accordance with the terms of the underlying contract." and "The value date is the day on which the payment, transfer instruction, or other obligation is due and the associated funds and securities are typically available to the receiving participant." and "A payment is final at the point in time when it becomes irrevocable and unconditional. This precise moment typically depends on the underlying legal regime and the rules of the payment system itself."; settlement modes "Payment systems can be categorised generally into real-time gross settlement (RTGS) systems, deferred (or designated-time) net settlement (DNS) systems" and "RTGS is the real-time settlement of payments, transfer instructions, or other obligations individually on a transaction-by-transaction basis." and "Multiple-batch settlement based on a DNS mechanism, for example, may expose participants to settlement risks for the period during which settlement is deferred."; the benefit of netting "netting reduces the number and value of deliveries and payments needed to settle a given set of trades, thereby reducing liquidity risks and transaction costs"; conditional settlement of linked obligations "If an FMI settles transactions that involve the settlement of two linked obligations (for example, securities or foreign exchange transactions), it should eliminate principal risk by conditioning the final settlement of one obligation upon the final settlement of the other.". The scope statement remains as recorded: the principles apply to systems with systemic importance - payment systems, central securities depositories, securities settlement systems, central counterparties and trade repositories. Retrieval method (2026-11-03): the registered d101.htm landing page returns 200 and links bis.org/publications/principles-financial-market-infrastructures.pdf (CPSS-IOSCO, April 2012, 1,117,912 bytes, %PDF-1.3), extracted with pdftotext in both -layout and -raw modes and checked paragraph by paragraph. **Only complete sentences from continuous numbered or body paragraphs are quoted**: Annex H is a two-column glossary whose term/definition row alignment drifts across page breaks (page 175 visibly misaligns delivery versus payment / dematerialisation / derivative against three definitions), so no glossary row is cited here. |
| [2] Board of Governors of the Federal Reserve System | The Fedwire Funds Service is a real-time gross settlement system for depository institutions whose transfers are immediate, final and irrevocable. |
| [3] European Central Bank | TARGET Services include T2, the Eurosystem's real-time gross settlement system, T2S for securities settlement and TIPS for instant payments. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “External debt stocks, total (DOD, current US$)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Bribery incidence (% of firms experiencing at least one bribe payment request)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Poverty Headcount ($4 a day)-Urban” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Vulnerable ($4-10 a day) Headcount-Urban” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Poverty Gap ($2.50 a day)-Urban” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Employers-Bottom 40 Percent (%), Female” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

The bracketed numbers in the text refer to the sources below.

1. Committee on Payment and Settlement Systems and IOSCO. "Principles for financial market infrastructures." Bank for International Settlements, 2012. License: BIS terms (attribution, non-commercial). <https://www.bis.org/cpmi/publ/d101.htm> (accessed 2026-10-30)
2. Board of Governors of the Federal Reserve System. "Fedwire Funds Service - About." License: public domain. <https://www.federalreserve.gov/paymentsystems/fedfunds_about.htm> (accessed 2026-10-30)
3. European Central Bank. "TARGET Services." License: ECB statistics terms (attribution). <https://www.ecb.europa.eu/paym/target/html/index.en.html> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.sec.gov/> (accessed 2026-11-25)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *External debt stocks, total (DOD, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.DOD.DECT.CD> (accessed 2026-12-19)
8. World Bank. *Bribery incidence (% of firms experiencing at least one bribe payment request) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.BRIB.ZS> (accessed 2026-12-19)
9. World Bank. *Poverty Headcount ($4 a day)-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.HCount.Poor4uds> (accessed 2026-12-19)
10. World Bank. *Vulnerable ($4-10 a day) Headcount-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.HCount.Vul4to10> (accessed 2026-12-19)
11. World Bank. *Poverty Gap ($2.50 a day)-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.PGap.2.5usd> (accessed 2026-12-19)
12. World Bank. *Employers-Bottom 40 Percent (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.Employer.B40> (accessed 2026-12-19)
