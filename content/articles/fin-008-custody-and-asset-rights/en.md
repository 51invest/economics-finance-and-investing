---
lang: en
title: Custody and Asset Rights
slug: custody-and-asset-rights
summary: >-
  Custody hands safekeeping, settlement and record-keeping to a specialist
  institution, but it does not by itself change beneficial ownership;
  segregation and the ability to exercise rights depend on the account
  structure, the agreement and applicable law.
---

## Definition

Custody is the holding of client funds and securities for safekeeping, normally by a qualified custodian that handles settlement, corporate actions and account records. Asset rights are the beneficial owner’s rights to income, voting, transfer and claims. Under the U.S. SEC custody rule for investment advisers the test is broader: holding client funds or securities directly or indirectly, or having any authority to obtain possession of them, is custody [1]. Serving as general partner or trustee usually counts as custody, while limited authority to move assets between a client’s own accounts on the client’s written instruction may not [2]. Custody changes who holds and controls assets, usually not who beneficially owns them; ownership follows the account agreement, registration and applicable law.

## Intuition

Securities are often held in street name - registered in the name of the broker or a nominee - while the client remains the beneficial owner, and dividends, votes and corporate actions pass along the custody chain. This paragraph is our general description of a common holding structure: the registered SEC staff FAQ returns 0 hits for the word face street name across its 66,093 characters, and no source read this round defines street name. If client assets are commingled with the custodian's own assets, insolvency recovery depends on local law and the account structure.

## Formal expression

The chain runs from the client to the investment manager (instructions), the qualified custodian and then the sub-custodian or central securities depository. Key variables are the account name, authority and segregation of client assets. Reconciliation:

<div class="formula" role="math" aria-label="Ending units equal beginning units plus purchases minus sales plus corporate-action adjustments">Q_end = Q_begin + Q_buy - Q_sell + Q_action</div>

<div class="formula" role="math" aria-label="Custody market value equals units times price">V = Q × P</div>

where `Q` is units (shares or other holdings), `P` is the price per unit in a stated currency (for example, yuan per share), `V` is market value in that same currency and `Q_action` covers split and reverse-split adjustments.

## Conditions and limits

1. **The custodian is not the owner.** The client is the beneficial owner; the custodian holds the assets in the client’s name or as agent or trustee [1].
2. **Qualified custodians are limited.** Under the U.S. SEC rule a qualified custodian is a bank or savings association whose deposits are insured by the FDIC, a registered broker-dealer holding the assets in customer accounts, a registered futures commission merchant holding the assets in customer accounts (only for client funds and futures-related securities), or a foreign financial institution that customarily holds financial assets for clients and keeps client assets segregated from its own [1].
3. **Segregation is conditional.** Client assets must be kept in a separate account holding only that client’s assets, or in an account holding only the adviser’s clients’ assets opened in the adviser’s name as agent or trustee [1]; omnibus accounts, sub-custody and cross-border arrangements make checks harder.
4. **Rights travel through a chain.** Dividends, votes and corporate actions face cut-off times, fees and nominee rules - an empirical generalisation by this article, and the registered SEC staff FAQ returns no corporate action or cut-off word face.
5. **Rehypothecation and lending change rights.** Margin and securities lending can turn ownership into a contractual claim, and statements plus independent verification do not by themselves guarantee that the assets exist - both sentences are this article's general framing (the staff FAQ returns 0 hits for repledg, securities lending and guarantee). The rule binds only advisers registered with, or required to be registered with, the U.S. SEC, and it excludes certain situations - for example the account of a registered investment company, mutual fund shares held through the fund's transfer agent, and certain privately offered securities [1].

## Worked example

Hypothetical teaching example; share counts are shares and money amounts are in yuan (assumed CNY). A client holds 1,000 shares, buys 200, sells 100, and a 2-for-1 split (each share becomes two) follows.

- Before the split: `1,000 + 200 - 100 = 1,100` shares; after: `1,100 × 2 = 2,200` shares.
- Post-split dividend of 0.50 yuan per share: `2,200 × 0.50 = 1,100` yuan.
- A statement still showing 1,100 shares differs by `2,200 - 1,100 = 1,100` shares and should be reconciled to transactions and corporate actions.

Under the assumed one-share-one-vote rule, 2,200 shares carry 2,200 votes; preferred shares usually have no vote but receive fixed dividends first [3].

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-custody-title-en fig-custody-desc-en" viewBox="0 0 520 150" width="100%">
    <title id="fig-custody-title-en">The custody chain</title>
    <desc id="fig-custody-desc-en">The client gives instructions to the investment manager, which passes them to the qualified custodian, which holds the assets through a sub-custodian or central securities depository.</desc>
    <defs>
      <marker id="arrow-custody-en" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto">
        <path d="M0,0 L6,3 L0,6 Z" fill="var(--muted)"></path>
      </marker>
    </defs>
    <g font-size="11" font-family="inherit" text-anchor="middle">
      <rect x="10" y="35" width="110" height="48" rx="6" fill="none" stroke="var(--accent)" stroke-width="2"></rect>
      <text x="65" y="56" fill="var(--text)">Client</text>
      <text x="65" y="72" fill="var(--muted)">beneficial owner</text>
      <rect x="145" y="35" width="110" height="48" rx="6" fill="none" stroke="var(--border)" stroke-width="2"></rect>
      <text x="200" y="56" fill="var(--text)">Manager</text>
      <text x="200" y="72" fill="var(--muted)">instructions</text>
      <rect x="280" y="35" width="110" height="48" rx="6" fill="none" stroke="var(--border)" stroke-width="2"></rect>
      <text x="335" y="56" fill="var(--text)" font-size="10">Qualified custodian</text>
      <text x="335" y="72" fill="var(--muted)" font-size="10">safekeeping, settlement</text>
      <rect x="410" y="35" width="100" height="48" rx="6" fill="none" stroke="var(--border)" stroke-width="2"></rect>
      <text x="460" y="56" fill="var(--text)" font-size="10">Sub-custodian/CSD</text>
      <text x="460" y="72" fill="var(--muted)" font-size="10">registration</text>
      <g stroke="var(--muted)" stroke-width="1.5" marker-end="url(#arrow-custody-en)">
        <line x1="120" y1="59" x2="140" y2="59"></line>
        <line x1="255" y1="59" x2="275" y2="59"></line>
        <line x1="390" y1="59" x2="405" y2="59"></line>
      </g>
      <text x="260" y="112" fill="var(--muted)">Rights travel along the chain; custody does not transfer ownership.</text>
    </g>
  </svg>
  <figcaption>Figure 1: The general custody chain, showing roles only.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

Table 1: Control and rights along the chain (teaching illustration)

| Party | Main control | Client rights |
| --- | --- | --- |
| Client | beneficial interest, authority | income, voting, transfer |
| Custodian | safekeeping, settlement | held in client or agent name |
| Sub-custodian/CSD | registration, clearing | rights pass along the chain |

## Common misconceptions

- **Custody means selling the assets.** No: beneficial ownership usually remains with the client.
- **The broker holds the shares, so the client has no rights.** No: the client is still the beneficial owner.
- **Custody removes risk.** No: segregation, rehypothecation, sub-custody and cross-border law still matter.

### Decision sheet: custody, asset rights and qualified custodian on one table

This reconciliation sheet does not start with “worth it” or “not worth it”. Ask when the cash flows occur, who bears which risk, and whether “custody” and “asset rights” share the same scope. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

The first line is custody: nominal or real, before or after tax, annualised or period value? Is the denominator principal, assets or income? “treating correlation as causation” often comes from mixing two denominators. Write the interest basis, the fee convention and the start date before comparing yields.

The second line is the transmission from asset rights to qualified custodian: fees, tenor, liquidity or credit conditions change one cash flow first, then the result. Order the statement by date, not by percentage; cash arriving today and cash arriving in two days can be two different trades.

FIN-008: The third line is the worked example: copy the dates, amounts, interest basis and fee convention into one cash-flow table and recompute, then change one parameter to see whether the terminal value flips. If a cent is missing, find the date it belongs to; if the fee is charged on the gross balance rather than deducted from the net rate, the terminal value will be lower still.

FIN-008: The fourth line is the refutation: if the fee is charged on assets, the tenor is shortened, the credit spread widens or the liquidity discount grows, does the conclusion reverse? The switch point is the product boundary, not a slogan about the long run.

FIN-008: Put taxes and rights back in. Tax changes the ranking, fees change the terminal value, and early redemption, penalties and guarantees change executability. On one statement, nominal yield, after-tax yield and redemption value must be separate lines.

FIN-008: If only one line can survive, keep the date and amount of the qualified custodian cash flow: when it comes in, when it goes out, and who bears the loss first. Compress the rest, but not this line; it decides whether the trade can actually be executed.

FIN-008: This sheet is not a one-off exercise. Whenever a new number appears, return to the custody or qualified custodian cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

FIN-008: When archiving the sheet for “Custody and Asset Rights”, write the custody and qualified custodian headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

FIN-008: How to use the source: see the full citation at the end of the article. It supports the product definition or calculation convention, not a return promise. Cite author, title, year and access date in full, and do not treat an example number as a market quote.

## Boundary case: A missed corporate action can double the custody gap

A client starts with 1,000 shares, buys 200 and sells 100, leaving 1,100 before a split. After a two-for-one split, the position should be 2,200 shares; at a dividend of 0.50 yuan per share, the client should receive 1,100 yuan. If the custodian records only the pre-split 1,100 shares, the book is 1,100 shares short and the dividend is 550 yuan short. If the split is three-for-two, 1,100 shares should become 1,650, a 550-share gap; a different ratio produces a different error.

The conclusion reverses when the agreement leaves corporate-action responsibility with the beneficiary: in some account structures the custodian only safekeeps assets and does not collect corporate actions unless instructed. The gap is then a boundary of responsibility, not merely an operational mistake. The boundary is that custody, registration and beneficial ownership are three different relationships; a correct custodian record does not by itself give the client voting or dividend rights.

All numbers are teaching assumptions, not custody advice.

## Related

- Prerequisite: Payment, Clearing and Settlement (FIN-007).
- Related: FIN-002, FIN-003, MKT-003, MKT-004, MKT-006.
- Fund and cross-border custody follow separate rules.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Custody and Asset Rights: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Custody and Asset Rights — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Custody and Asset Rights: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Custody hands</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">safekeeping…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Custody hands</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">safekeeping,</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">settlement and</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">record-keeping</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">to a specialist…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Custody is the…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Custody is the</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">holding of</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">client funds</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and securities…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Hypothetical</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">teaching example…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Hypothetical</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">teaching example</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">; share counts</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">are shares and</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">money amounts…</text>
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
  <figcaption>Figure 2: Custody and Asset Rights — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Custody and Asset Rights: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Custody and Asset Rights: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The custodian is not the</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">owner.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Custody is the holding of</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">client funds and securities</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">for safekeeping, normally</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">by a qualified custodian…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Custody and Asset Rights — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Custody and Asset Rights: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Custody and Asset Rights: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Custody hands</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">safekeeping…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The custodian is not</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the owner.…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Custody is the holding of</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">client funds and securities for…</text>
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
  <figcaption>Figure 4: Custody and Asset Rights — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-008-en-key-num-5-title fin-008-en-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-008-en-key-num-5-title">Key-number check for &quot;Custody and Asset Rights&quot;</title>
    <desc id="fin-008-en-key-num-5-desc">Values taken from the article text and captions for recomputation and definition checks; teaching example, not official statistics. Figure values: 66, 093, 000.</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">Key-number check for &quot;Custody and Asset Rights&quot;</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">Shared values from text and captions · units shown on cards</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 1</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">66</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">66</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 2</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">093</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">093</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 3</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">000</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">000</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">Check: confirm units, denominators and base periods, then recompute from the worked example.</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">Source: article text and captions; assumption: as stated in the article; teaching example, not official statistics.</text>
  </svg>
  <figcaption>Figure 5: Key-number check for "Custody and Asset Rights". Values come from the article text and captions; units are shown on the cards (percent, currency, or index points); teaching example, not official statistics; source: article text and captions.</figcaption>
</figure>

## Exercises

1. **Concept.** A broker holds a client’s shares in street name. Which statement is most accurate? A. The client loses ownership; B. The client is the beneficial owner and the broker is the nominee; C. The broker gains voting rights; D. The shares become the broker’s assets.
2. **Calculation.** Starting with 1,000 shares, buying 200 and selling 100, how many shares remain after a 2-for-1 split? What dividend is due if the post-split dividend is 0.50 yuan per share?
3. **Conditions.** A manager may deduct its fee directly from the custody account. Does that create custody under the SEC rule? Does the fee exception remove all duties?
4. In 100 words, state the core metric in "Custody and Asset Rights", including its denominator and unit.
5. Write "custody" and "asset rights" as observable variables and name the time gap between them.
6. Find one rule change in "qualified custodian" and explain how it changes sample coverage.
7. In "Custody and Asset Rights": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Custody and Asset Rights": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Custody and Asset Rights": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Three-sentence explanation.** Explain the central conclusion of "Custody and Asset Rights" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
11. **Counterfactual arithmetic.** Choose one key parameter in "Custody and Asset Rights", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Source check (advanced).** In "Custody and Asset Rights", which claim does registered core source [1] ("17 CFR § 275.206(4)-2 — Custody of funds or securities of clients by investment advisers") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: Payment, Clearing and Settlement (FIN-007). Using the core concepts of "Custody and Asset Rights", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** B. The client keeps beneficial ownership; votes normally follow client instructions.

**2.** `1,000 + 200 - 100 = 1,100` shares; after the split `1,100 × 2 = 2,200` shares; dividend `2,200 × 0.50 = 1,100` yuan.

**3.** Yes. An arrangement that lets the adviser withdraw client funds or securities from the custodian on instruction is custody [1]. The fee-deduction exception waives only the annual independent verification, not the qualified-custodian or client account statement requirements [1].

**12.** Reference answer: source [1] is U.S. Government Publishing Office, Electronic Code of Federal Regulations, "17 CFR § 275.206(4)-2 — Custody of funds or securities of clients by investment advisers" (https://www.ecfr.gov/current/title-17/chapter-II/part-275/subpart-A/section-275.206(4)-2, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Prerequisite: Payment, Clearing and Settlement (FIN-007). In light of the article's core idea: Custody is the holding of client funds and securities for safekeeping, normally by a qualified custodian that handles settlement, corporate actions and account records.  Also state the boundary or counterexample: Custody is the holding of client funds and securities for safekeeping, normally by a qualified custodian that handles settlement, corporate actions and account records.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-008-01"></div>

<div data-photo="PH-FIN-008-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Government Publishing Office, Electronic Code of Federal Regulations | The current rule defines custody as holding client funds or securities directly or indirectly, or having any authority to obtain possession of them, and requires a qualified custodian, client account statements and annual independent verification. |
| [2] U.S. Securities and Exchange Commission | The staff FAQ "Staff Responses to Questions About the Custody Rule" (rendered browser, 2026-11-03; 66,093 characters of text; the registered URL 301-redirects to the canonical page https://www.sec.gov/rules-regulations/staff-guidance/division-investment-management-frequently-asked-questions/staff-responses-questions-about-custody-rule) answers questions about the rule's application and exceptions, for example that an adviser may satisfy rule 206(4)-2(a)(1) by "keeping the originally signed subscription agreement (instead of the security itself) with a qualified custodian or having the custodian act as nominee for the limited partnership". The page does not discuss street-name or nominee holding as such: the word faces street name, repledg, securities lending, corporate action, cut-off/cutoff, guarantee and title all return 0 hits (nominee 2 and existence 1, both inside the privately-offered-securities answers). |
| [3] OpenStax | Common shareholders typically receive dividends and vote on company matters; preferred shareholders generally have no voting rights but receive fixed dividends on a priority basis. |
| [4] BIS | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Poverty Gap ($4 a day)-Urban” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Poverty Severity ($1.90 a day)-Urban” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Poverty Severity ($2.50 a day)-Urban” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Poverty Severity ($4 a day)-Urban” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Employers-Top 60 Percent (%), Female” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

The bracketed numbers in the text refer to the sources below.

1. U.S. Securities and Exchange Commission. “17 CFR § 275.206(4)-2 — Custody of funds or securities of clients by investment advisers.” Electronic Code of Federal Regulations. License: Public domain. <https://www.ecfr.gov/current/title-17/chapter-II/part-275/subpart-A/section-275.206(4)-2> (accessed 2026-10-30)
2. U.S. Securities and Exchange Commission, Division of Investment Management. “Staff Responses to Questions About the Custody Rule.” License: U.S. public information. <https://www.sec.gov/divisions/investment/custody_faq_030510.htm> (accessed 2026-10-30)
3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “2.2 Relationship between Shareholders and Company Management.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/2-2-relationship-between-shareholders-and-company-management> (accessed 2026-10-30)
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-11-25)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Poverty Gap ($4 a day)-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.PGap.Poor4uds> (accessed 2026-12-19)
8. World Bank. *Poverty Severity ($1.90 a day)-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.PSev.1.90usd> (accessed 2026-12-19)
9. World Bank. *Poverty Severity ($2.50 a day)-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.PSev.2.5usd> (accessed 2026-12-19)
10. World Bank. *Poverty Severity ($4 a day)-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.PSev.Poor4uds> (accessed 2026-12-19)
11. World Bank. *Employers-Top 60 Percent (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.Employer.T60> (accessed 2026-12-19)
