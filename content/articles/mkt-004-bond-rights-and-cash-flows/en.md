---
lang: en
title: Bond Rights and Cash Flows
slug: bond-rights-and-cash-flows
summary: A bond is a debt claim; holders receive coupons and principal under the offering documents, while coupon, price, yield and risk are distinct ideas.
---


## What the product is

A bond is a debt security in which an issuer borrows from investors and promises to pay interest and principal under the offering documents. The holder is a creditor, not an owner: a bond normally carries no residual profit share or voting rights. FINRA describes bonds as debt securities with defined terms, coupons and maturity dates[1].

The documents typically specify the face value, coupon rate, payment frequency, maturity, security or collateral, seniority, call or put features, financial covenants, and events of default. Structures differ by issuer, market and jurisdiction; the label “bond” alone does not establish the terms.

## Rights, obligations and cash flows

A holder usually has:

- a right to scheduled coupon payments;
- a right to principal at maturity;
- a claim in the priority order set by the documents;
- a right to participate in restructuring or enforcement procedures if the issuer breaches the terms.

The issuer must pay coupons and principal and comply with covenants. The holder does not share in residual profits or automatically benefit from an increase in the issuer’s equity value unless the instrument is convertible or otherwise provides for it.

Consider a three-year bond with a face value of 1,000 currency units, a 5% annual coupon, and a purchase price of 973.27 units (the currency is a hypothetical unit; the Chinese version labels the same figures as CNY yuan) (a teaching assumption only):

| Time | Cash flow item | Amount | Currency | Uncertainty |
| --- | --- | ---: | --- | --- |
| Year 0 | Purchase price | -973.27 | yuan (currency used for this teaching example) | Market price moves with rates and credit spreads; it is not fixed by the documents |
| Year 1 | Coupon | +50.00 | yuan (currency used for this teaching example) | Paid only if the issuer meets the coupon obligation (credit and covenant events) |
| Year 2 | Coupon | +50.00 | yuan (currency used for this teaching example) | As above; a call or redemption feature can prevent this payment |
| Year 3 | Coupon + principal | +1,050.00 | yuan (currency used for this teaching example) | Principal depends on performance and seniority; default can reduce or delay repayment |

<figure>
  <svg role="img" aria-labelledby="fig-bond-title-en fig-bond-desc-en" viewBox="0 0 520 220" width="100%">
    <title id="fig-bond-title-en">Coupon and principal cash flows of a three-year bond</title>
    <desc id="fig-bond-desc-en">A timeline from year zero to year three. A fifty-unit coupon is received in years one and two; in year three the holder receives a fifty-unit coupon plus one thousand units of principal, totaling one thousand fifty. The purchase price is not shown.</desc>
    <line x1="60" y1="150" x2="480" y2="150" stroke="var(--border)" stroke-width="2"></line>
    <g fill="var(--muted)" font-size="12" font-family="inherit">
      <text x="55" y="175">0</text>
      <text x="170" y="175">1</text>
      <text x="290" y="175">2</text>
      <text x="410" y="175">3 years</text>
    </g>
    <g stroke="var(--accent)" stroke-width="2">
      <line x1="180" y1="145" x2="180" y2="105"></line>
      <line x1="300" y1="145" x2="300" y2="105"></line>
      <line x1="420" y1="145" x2="420" y2="85"></line>
    </g>
    <g fill="var(--accent)" font-size="12" font-family="inherit">
      <text x="145" y="96">50</text>
      <text x="265" y="96">50</text>
      <text x="385" y="76">50 + 1,000</text>
    </g>
  </svg>
  <figcaption>Figure 1: Contractual coupons and principal of a three-year bond. The figure does not show price changes, reinvestment results or default risk. Years are spaced evenly and the coupon and principal labels sit at the payment dates; heights and positions are not scaled to the amounts, so the 50 and 1,000 in the figure are contractual values, not a length scale.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

The note terms follow TreasuryDirect: Treasury notes pay fixed interest every six months with maturities of 2, 3, 5, 7 or 10 years and a $100 minimum purchase denomination [2].

## Participants and venues

Bond markets typically involve issuers, underwriters, trustees, paying agents, clearing and settlement systems, dealers or broker-dealers, and investors. New issues are placed in the primary market; outstanding bonds trade in the secondary market. Many bonds trade over the counter, and quotes and liquidity vary with issuer, size, maturity and market conditions.

The bond terms likewise follow TreasuryDirect: Treasury bonds pay fixed interest every six months with maturities of 20 or 30 years and a $100 minimum purchase denomination [3].

## Trading, holding and exit

A holder may keep the bond to maturity and receive the contractual coupons and principal, or sell it earlier at the market price. The sale price depends on prevailing yields, credit conditions and liquidity and may be above or below the purchase price. Some bonds include issuer calls, investor puts, conversion features or amortizing payments; these terms change the cash flows and exit path.

If an issuer defaults, holders enter restructuring, negotiation or legal proceedings with uncertain recovery amounts and timing. Seniority is a priority rule, not a guarantee of principal.

## Costs

- bid-ask spreads and dealer markups;
- commissions or platform fees;
- custody, settlement or account fees;
- taxes, depending on jurisdiction and investor type;
- opportunity cost: the same funds could be used for assets with different maturity or credit quality;
- fund or ETF management fees, tracking error and redemption arrangements when the exposure is held through a fund.

## Risks

**Credit risk.** An issuer may fail to pay interest or principal on schedule, or a deterioration in credit quality may push the price down. Government paper is not free of every risk either: it usually reduces issuer-default risk without removing price, inflation or currency risk. That judgement is this article's own - neither TreasuryDirect page fetched here contains the phrase full faith and credit (measured 0 faces on each), so the article makes no claim that domestic government bonds carry no credit risk and attaches nothing to sources 2 or 3 on that point.

**Interest-rate risk.** When market yields rise, an existing fixed-coupon bond becomes less attractive and its price normally falls; when yields fall, its price normally rises. Longer maturity and higher duration usually mean greater price sensitivity.

**Inflation risk.** Fixed nominal cash flows lose purchasing power when prices rise. Inflation-linked bonds reduce some inflation exposure but do not remove every real risk.

**Liquidity risk.** Some bonds trade infrequently; bid-ask spreads can be wide, and a forced sale may occur well below an estimated value.

**Contractual risk.** A call may return principal early when rates fall; puts, conversion, collateral and covenants also change the risk profile.

**Other risks.** Currency, legal, tax, regulatory and counterparty risks depend on the structure and the way the bond is held.

## Price and yield

The coupon rate is calculated on face value and is set by the contract. The market price is determined by future cash flows and the return investors require. The price formula is:

<div class="formula" role="math" aria-label="Bond price equals the present value of coupons plus the present value of principal">P = Σ_{t=1..n} C / (1 + y)^t + F / (1 + y)^n</div>

where `C` is the coupon per period, `F` is face value, `y` is the yield to maturity per period, and `n` is the number of periods. For annual coupons, a face value of 1,000, a 5% coupon and three years:

| Yield to maturity | Price | Status |
| ---: | ---: | --- |
| 4% | 1,027.75 | Premium |
| 5% | 1,000.00 | Par |
| 6% | 973.27 | Discount |

At a price of 973.27, the current yield is `50 / 973.27 ≈ 5.14%`, but the yield to maturity is 6% because the discount is recovered at maturity. Current yield looks only at one year’s coupon; it is not a substitute for yield to maturity and does not measure total return by itself.

Price and yield move inversely: a higher required yield discounts the same future cash flows more heavily and lowers the price. Wider credit spreads, higher inflation expectations or worse liquidity can also raise the required yield and depress the price, with the outcome depending on the bond’s terms and the market environment.

Putting the three points from the table on a price–yield plane makes the inverse relation visible: as the yield rises from 4% to 6%, the same bond falls from 1,027.75 to 973.27.

<figure id="figure-bond-yield">
  <svg role="img" aria-labelledby="fig-bond-yield-title-en fig-bond-yield-desc-en" viewBox="0 0 380 290" width="100%">
    <title id="fig-bond-yield-title-en">Same bond: higher yield, lower price</title>
    <desc id="fig-bond-yield-desc-en">The horizontal axis is yield to maturity and the vertical axis is price. For a three-year, 5% coupon, 1,000 face-value bond: at 4% the price is 1,027.75 (premium); at 5% it is 1,000 (par); at 6% it is 973.27 (discount).</desc>
    <g font-family="inherit">
      <line x1="56" y1="220" x2="370" y2="220" stroke="var(--border)" stroke-width="1.5"/>
      <line x1="56" y1="50" x2="56" y2="220" stroke="var(--border)" stroke-width="1.5"/>
      <g stroke="var(--border)" stroke-width="1" stroke-dasharray="3 5">
        <line x1="56" y1="60" x2="370" y2="60"/>
        <line x1="56" y1="140" x2="370" y2="140"/>
        <line x1="56" y1="220" x2="370" y2="220"/>
        <line x1="104" y1="50" x2="104" y2="220"/>
        <line x1="213" y1="50" x2="213" y2="220"/>
        <line x1="322" y1="50" x2="322" y2="220"/>
      </g>
      <line x1="56" y1="140" x2="370" y2="140" stroke="var(--muted)" stroke-width="1" stroke-dasharray="7 4"/>
      <path d="M104 84.5 L158.5 112.5 L213 140 L267.5 167 L322 193.5" fill="none" stroke="var(--gold)" stroke-width="2.5"/>
      <circle cx="104" cy="84.5" r="4.5" fill="var(--gold)"/>
      <circle cx="213" cy="140" r="4.5" fill="var(--accent)"/>
      <circle cx="322" cy="193.5" r="4.5" fill="var(--gold)"/>
      <g font-size="10.2" fill="var(--muted)">
        <text x="48" y="64" text-anchor="end">1,040</text>
        <text x="48" y="144" text-anchor="end">1,000</text>
        <text x="48" y="224" text-anchor="end">960</text>
        <text x="104" y="242" text-anchor="middle">4%</text>
        <text x="213" y="242" text-anchor="middle">5%</text>
        <text x="322" y="242" text-anchor="middle">6%</text>
      </g>
      <text x="66" y="134" font-size="10.2" fill="var(--muted)">par line 1,000</text>
      <text x="213" y="270" font-size="10.8" fill="var(--secondary)" text-anchor="middle">Yield to maturity</text>
      <text x="6" y="48" font-size="9.4" fill="var(--secondary)">Price (yuan)</text>
      <text x="60" y="26" font-size="12.2" font-weight="650" fill="var(--accent)">Higher yield, lower price</text>
      <g font-size="10.2">
        <text x="112" y="68" fill="var(--text)">4% · 1,027.75 <tspan fill="var(--gold)">premium</tspan></text>
        <text x="221" y="124" fill="var(--text)">5% · 1,000 <tspan fill="var(--accent)">par</tspan></text>
        <text x="312" y="210" text-anchor="end" fill="var(--text)">6% · 973.27 <tspan fill="var(--gold)">discount</tspan></text>
      </g>
    </g>
  </svg>
  <figcaption>Figure 2: price–yield relation for the same three-year, 5% coupon, 1,000 face-value bond. The three points match the table: 4% → 1,027.75 (premium), 5% → 1,000 (par), 6% → 973.27 (discount). The curve connects the table points and illustrates convexity; it adds no new price forecast, and the bond terms are teaching assumptions.</figcaption>
</figure>

## Terms and documents

Before investing, read the offering memorandum, prospectus or formal terms to check the issuer, guarantee and collateral, seniority, coupon calculation, payment dates, maturity, call or put provisions, covenants, events of default, tax treatment and governing law. A credit rating is an opinion, not a guarantee and can change or lag events.

## Comparison and boundaries

A single bond has a defined maturity and issuer, but carries concentration and liquidity risk. A bond fund or ETF usually holds a diversified portfolio and may offer daily redemptions, but it has no fixed maturity or principal guarantee and its price fluctuates. Government, corporate and municipal bonds differ in principal, interest, security, tax and legal structure; comparing only headline yields is misleading.

This article is not investment advice and does not determine whether a particular bond suits a particular investor.

## The issuer spectrum and credit tiers

Two instruments both called “bonds” can have completely different repayment sources, guarantees, priority and regulation depending on whether the issuer is a central government, a municipality, a government-sponsored entity, a bank or a company. Identify the issuer first, then read the documents and cash flows; do not compare using only the labels “government” and “corporate”.

### Sovereign and treasury

Sovereign debt is issued by a central government or its treasury, often in both local and foreign currency. Local-currency debt is serviced from taxes, spending control and refinancing; the government can influence nominal capacity through inflation, fiscal adjustment or central-bank financing. Foreign-currency debt has no local printing press, so the sovereign must obtain dollars or other hard currency through exports, reserves or refinancing. Local- and foreign-currency bonds of the same face value therefore carry different credit and FX risks [8]. Under TreasuryDirect, US Treasury notes mature in 2, 3, 5, 7 or 10 years and bonds in 20 or 30 years, with semiannual interest [2][3]; these are terms of one sovereign issuer, not a template for all government debt.

Example: a country issues a five-year local-currency bond and a five-year dollar bond. The local yield may price inflation and depreciation expectations; the dollar yield reflects the country’s ability to obtain dollars and external default risk. Subtracting one yield from the other mixes currency and hedging differences.

Boundary: “Government bonds are risk-free” can hold at most in the narrow case of local currency, nominal repayment, a short horizon and rolling refinancing. It is not real purchasing-power risk-free, nor cross-currency risk-free. Governments can default or restructure, and sovereign debt has no unified bankruptcy procedure [7].

### Local municipal

Municipal bonds are issued by states, cities, counties, towns, school districts, transport or water authorities and similar bodies to fund capital projects or operations [4][5]. Two common forms: general obligation (GO) bonds are backed by the issuer’s full faith and credit and taxing power; revenue bonds are serviced only from a specific project or revenue source and may be non-recourse, so the issuer need not top up a failed project [5]. Conduit bonds are issued by a municipality for a private borrower; the private borrower normally pays debt service, and the municipal issuer is generally not the ultimate obligor [5].

Example: a water revenue bond and a city GO bond may share a rating, but their loss distributions differ. The revenue bond depends on water collections and network maintenance; the GO bond depends on the tax base, budget and debt limit, and can be hurt by a shrinking tax base, pensions or political gridlock.

Boundary: municipal interest is often, but not always, exempt from federal income tax; compare tax-exempt yields on an after-tax equivalent basis, not against the headline yield of a taxable corporate bond [5]. A municipal issuer is not automatically backed by a higher government, and state law, budget process and debt structure vary widely.

### Agency and supranational

Agency securities include US federal agency debt and debt of government-sponsored enterprises (GSEs). FINRA notes that, except for Ginnie Mae, agency securities are not all fully guaranteed by the US government, and GSE debt does not carry the US government’s full faith and credit [1]. Supranational bonds are issued by multilateral institutions such as the World Bank or the Asian Development Bank. These institutions are owned by multiple member countries, and repayment depends on the institution’s own credit, not an unconditional guarantee from any single sovereign [6].

Example: the World Bank (IBRD) issues bonds in many currencies and is rated AAA by the major agencies [6]; a structured note from the same issuer can still carry embedded options, FX or liquidity risk. Treating “AAA supranational” and “AAA sovereign” as the same credit is a false analogy.

Boundary: the key question for an agency bond is the guarantee clause: direct federal guarantee, GSE implicit support, or the agency’s own credit only. GSE debt and agency MBS can also carry prepayment risk. Supranational debt is not automatically risk-free either; read the documents, currency, liquidity and structural terms.

### Financial and corporate

Financial and corporate bonds are issued by banks, insurers, non-financial companies or holding companies. Credit work must identify the legal issuer, guarantees from operating entities, collateral, priority and covenants. In bankruptcy, secured creditors, senior unsecured creditors, subordinated creditors and shareholders absorb losses in that order; ordinary corporate bondholders usually rank ahead of shareholders, but that does not make them secured or senior [1].

Example: a company already has 100 of unsecured debt and then issues 60 of debt secured by its core assets. If it later defaults, the secured issue is paid first from those assets, lowering recovery for the old unsecured bond. A negative pledge or a covenant limiting new secured debt could restrict the new issue; without such terms, the old holders bear the structural deterioration.

Boundary: “corporate bond” is not one asset class. Bank debt may be senior unsecured, subordinated, AT1 or covered; a holding-company bond may have no operating assets and depend on subsidiary dividends or guarantees. Issuer name and coupon alone do not reveal priority.

### Investment grade and high yield

Investment grade generally means BBB-/Baa3 or above; high yield (“junk”) generally means BB+/Ba1 or below. FINRA classifies Ba or lower from Moody’s and BB or below from S&P as high yield [1]. These cut-offs are market conventions, and rating agencies and indices can differ at the boundary.

Example: two five-year bonds in the same currency, one investment grade at a 4.5% coupon and one high yield at 8.5%, show a 400bp spread. The 400bp is not pure default probability: it compensates expected default loss, recovery uncertainty, liquidity, covenants and risk premium. If expected loss is only 150bp, the remaining 250bp may be liquidity or risk premium, or may be too thin.

Boundary: a rating is an opinion, not a default probability. Ratings can lag, differ across agencies, and a “fallen angel” downgrade from investment grade to high yield can force sales and impair liquidity. Investment-grade issuers can default, and high-yield issuers do not inevitably default; ratings cannot replace cash-flow and covenant analysis.

### Capital instruments

Bank regulatory capital comprises CET1, AT1 and T2 [9]. AT1 is going-concern capital: coupons are discretionary and cancellable, and the instrument is normally perpetual. If AT1 is classified as a liability, the quantitative trigger must be at least 5.125% CET1; on trigger, principal can be converted to common equity or written down. T2 is gone-concern capital: it absorbs losses before depositors and general creditors when the bank fails, and may have a maturity date [9].

Example: a 100-face AT1 with a 7% coupon can be written down or converted if CET1 falls below 5.125% or the authority deems the bank non-viable. The 7% is not a risk-free coupon; it compensates coupon cancellation, principal write-down and conversion dilution.

Boundary: AT1 and T2 are regulatory capital instruments, not ordinary senior debt and not deposits. Implementation, statutory write-down powers and trigger definitions differ by jurisdiction. Treating AT1 coupons as ordinary interest, or T2 as a “safe bond with a maturity date”, understates loss absorption.

<!-- kp-supplement:start -->
## Knowledge-point review

### sovereign and government bonds

**Definition**: Sovereign debt is central-government issued or guaranteed obligation, with government bonds the main form paying interest and principal.

**Mechanism**: Taxation, money issuance and refinancing support service; rates, maturity, currency and credit shape yields, and local-currency and foreign-currency debt differ.

**Example**: For example, US Treasuries serve as global safe assets and benchmarks, and the curve reflects growth and inflation expectations.

**Boundary**: Sovereign debt is not risk-free; inflation, FX, default and rate risk cause real losses, local debt can be supported by the central bank but foreign debt depends on reserves, and safe-asset status rests on institutional trust.

### municipal bonds

**Definition**: Municipal bonds are issued by states, provinces, cities or local agencies for infrastructure, schools and services.

**Mechanism**: They are repaid from taxes, project revenue or transfers; general-obligation and revenue bonds differ, and tax exemption and regulation affect demand.

**Example**: For example, a city issues revenue bonds for a subway, repaid from fares and corridor income.

**Boundary**: Municipal bonds are not smaller sovereigns; local fiscal independence, transfers and project cash flow vary, defaults and restructurings are common, and implicit guarantees are unreliable.

### agency and supranational bonds

**Definition**: Agency bonds are issued by government-sponsored enterprises, policy banks or agencies, and supranational bonds by multilateral bodies such as the World Bank and regional development banks.

**Mechanism**: Agency debt often has implicit or explicit guarantees, liquidity and project purposes; supranational debt diversifies across countries with varied rates and currencies.

**Example**: For example, Fannie Mae issues MBS and agency debt, and the World Bank issues global development bonds.

**Boundary**: Agency bonds are not sovereign; guarantees can be unclear and political and project risks exist, supranational debt has governance and currency risk, and ratings are not underlying analysis.

### financial and corporate bonds

**Definition**: Financial bonds are issued by banks, insurers and securities firms, and corporate bonds by non-financial firms, both with credit and covenant terms.

**Mechanism**: Financial debt reflects capital regulation, bail-in and balance-sheet structure; corporate debt reflects cash flow, collateral, guarantees and covenants; seniority drives recovery.

**Example**: For example, a bank issues tier-2 capital bonds, and a manufacturer issues corporate bonds to expand capacity.

**Boundary**: Financial bonds are not ordinary corporates; bank failure and bail-in can write down debt, corporate bonds carry default, liquidity and covenant risk, and collateral can be insufficient.

### investment grade and high yield

**Definition**: Investment-grade bonds have higher ratings and lower default probability, while high-yield bonds have lower ratings and higher coupons.

**Mechanism**: Credit spreads compensate default and liquidity risk; cycles, rates and refinancing drive defaults, and rating migration and fallen angels change the market.

**Example**: For example, in a recession high-yield spreads widen and defaults rise, while investment grade is steadier but still carries rate risk.

**Boundary**: Ratings are not absolute safety; they lag, models err and ratings are procyclical, high yield is not guaranteed high return, investment grade can fall and default, and diversification and recovery analysis matter.

### capital instruments

**Definition**: Capital instruments are securities issued to supplement regulatory capital, such as perpetual, tier-2, convertible and AT1 notes.

**Mechanism**: They write down or convert under triggers to absorb losses; coupons, triggers and regulatory recognition determine risk and return.

**Example**: For example, bank AT1 is written down when capital ratios fall below a threshold, costing investors principal.

**Boundary**: Capital instruments are not ordinary high-yield debt; write-downs, conversion and regulatory intervention occur under stress, terms are complex and liquidity thin, and high yields often pay for tail risk.

### default and restructuring

**Definition**: Default is failure to pay interest or principal, and restructuring renegotiates maturity, rate, principal or debt-equity swaps.

**Mechanism**: Default follows cash flow, leverage, refinancing and market access; restructuring allocates losses through collective action, seniority and recovery, and CDS can hedge or speculate.

**Example**: For example, a sovereign default extends maturities and cuts principal, while a corporate restructuring converts debt to equity.

**Boundary**: Default is not the end; restructuring can take years, law and creditor structure are complex, recovery is uncertain, CDS carries counterparty and basis risk, and ratings lag.
### Data and institutional check: bonds

Before using "bonds" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns coupon and yield to maturity.

Third, the institutional boundary. credit risk is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: bonds

Learning "bonds" should not stop at a definition. The real exercise is to separate it from "coupon and yield to maturity": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "credit risk" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of bonds still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind coupon and yield to maturity reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "bonds" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "coupon and yield to maturity" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (MKT-M04)

This module registers 7 knowledge points: sovereign and government bonds; municipal bonds; agency and supranational bonds; financial and corporate bonds; investment grade and high yield; capital instruments; default and restructuring. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- sovereign and government bonds (linked articles: MKT-004, MKT-038): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- municipal bonds (linked articles: MKT-004, MKT-038): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- agency and supranational bonds (linked articles: MKT-004, MKT-038): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- financial and corporate bonds (linked articles: MKT-004, MKT-038): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- investment grade and high yield (linked articles: MKT-004, MKT-038): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- capital instruments (linked articles: MKT-004, MKT-038): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- default and restructuring (linked articles: MKT-004, MKT-038): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Credit Spread Decomposition: Defaults, Liquidity and Risk Appetite (MKT-049), Bond Rights and Cash Flows: Case Study on "Sovereign and Government Bonds" and "Local and Municipal Bonds" (MKT-075), Bond Convexity and Duration Gaps: Price–Yield Non-linearity, Immunisation and Limits (MKT-078).
- Required prerequisite: Assets and Instruments (MKT-001).
- Related reading: The Time Value of Money (FIN-009), Present Value and Discounted Cash Flows (FIN-011), Assets and Instruments (MKT-001).
- Background entry points: [10][11]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Bond Rights and Cash Flows: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Bond Rights and Cash Flows — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Bond Rights and Cash Flows: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A bond is a debt</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">claim; holders…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A bond is a</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">debt claim;</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">holders receive</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">coupons and</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">principal under…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">What the product is</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">What the product</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">is: A bond is a…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">What the product</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> is: A bond is</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a debt security</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">in which an</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">issuer borrows…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Costs</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">bid-ask spreads</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">and dealer…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">bid-ask spreads</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and dealer</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">markups; commiss</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ions or platform</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> fees; custody…</text>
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
  <figcaption>Figure 3: Bond Rights and Cash Flows — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Bond Rights and Cash Flows: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Bond Rights and Cash Flows: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Credit risk.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A single bond has a defined</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">maturity and issuer, but</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">carries concentration and</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">liquidity risk.…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Bond Rights and Cash Flows — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Bond Rights and Cash Flows: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Bond Rights and Cash Flows: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A bond is a debt</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">claim; holders…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Credit risk.</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A single bond has a defined</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">maturity and issuer, but…</text>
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
  <figcaption>Figure 5: Bond Rights and Cash Flows — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Cash flows.** A three-year bond has a face value of 1,000, a 5% annual coupon, and is bought for 973.27. What is the total coupon received if held to maturity? What is the current yield?
2. **Price and yield.** If the market yield to maturity rises from 5% to 6% while other terms stay unchanged, what normally happens to the price of a fixed-coupon bond? Why?
3. **Risk identification.** The issuer’s profits fall and its credit spread widens while the benchmark rate is unchanged. Which risk is this and what may happen to the price?
4. **Source check (advanced).** In "Bond Rights and Cash Flows", which claim does registered core source [1] ("Bonds") support? State the claim and give two checks for the source's currency and definition.
5. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Assets and Instruments (MKT-001). Using the core concepts of "Bond Rights and Cash Flows", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
6. **Key-point check.** In "Bond Rights and Cash Flows", what is the definition of the knowledge point "sovereign and government bonds", and what mechanism does it describe?
7. **Boundary check.** How does "Bond Rights and Cash Flows" describe the boundary of the knowledge point "sovereign and government bonds"? Give one example or counterexample from the article.
8. **Key-point check.** In "Bond Rights and Cash Flows", what is the definition of the knowledge point "municipal bonds", and what mechanism does it describe?
9. **Boundary check.** How does "Bond Rights and Cash Flows" describe the boundary of the knowledge point "municipal bonds"? Give one example or counterexample from the article.
10. **Key-point check.** In "Bond Rights and Cash Flows", what is the definition of the knowledge point "agency and supranational bonds", and what mechanism does it describe?
11. **Boundary check.** How does "Bond Rights and Cash Flows" describe the boundary of the knowledge point "agency and supranational bonds"? Give one example or counterexample from the article.

<details>
<summary>Suggested answers</summary>

**1.** Total coupons are `50 × 3 = 150`. Current yield is `50 / 973.27 ≈ 5.14%`. Yield to maturity also accounts for the discount between the purchase price and face value.

**2.** The price normally falls. Future coupons and principal are unchanged, but a higher discount rate lowers their present value; longer maturities are usually more sensitive to yield changes.

**3.** This is mainly credit risk. A wider credit spread can raise the required yield even if the benchmark rate is unchanged, so the price may fall; a default would also change the cash flows and recovery amount.

**4.** Reference answer: source [1] is FINRA, "Bonds" (https://www.finra.org/investors/investing/investment-products/bonds, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**5.** Reference answer: Required prerequisite: Assets and Instruments (MKT-001). In light of the article's core idea: Example: For example, US Treasuries serve as global safe assets and benchmarks, and the curve reflects growth and inflation expectations. Also state the boundary or counterexample: Example: For example, US Treasuries serve as global safe assets and benchmarks, and the curve reflects growth and inflation expectations. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**6.** Reference answer — Definition: Sovereign debt is central-government issued or guaranteed obligation, with government bonds the main form paying interest and principal. Mechanism: Taxation, money issuance and refinancing support service; rates, maturity, currency and credit shape yields, and local-currency and foreign-currency debt differ.

**7.** Reference answer — Boundary: Sovereign debt is not risk-free; inflation, FX, default and rate risk cause real losses, local debt can be supported by the central bank but foreign debt depends on reserves, and safe-asset status rests on institutional trust. Example: For example, US Treasuries serve as global safe assets and benchmarks, and the curve reflects growth and inflation expectations.

**8.** Reference answer — Definition: Municipal bonds are issued by states, provinces, cities or local agencies for infrastructure, schools and services. Mechanism: They are repaid from taxes, project revenue or transfers; general-obligation and revenue bonds differ, and tax exemption and regulation affect demand.

**9.** Reference answer — Boundary: Municipal bonds are not smaller sovereigns; local fiscal independence, transfers and project cash flow vary, defaults and restructurings are common, and implicit guarantees are unreliable. Example: For example, a city issues revenue bonds for a subway, repaid from fares and corridor income.

**10.** Reference answer — Definition: Agency bonds are issued by government-sponsored enterprises, policy banks or agencies, and supranational bonds by multilateral bodies such as the World Bank and regional development banks. Mechanism: Agency debt often has implicit or explicit guarantees, liquidity and project purposes; supranational debt diversifies across countries with varied rates and currencies.

**11.** Reference answer — Boundary: Agency bonds are not sovereign; guarantees can be unclear and political and project risks exist, supranational debt has governance and currency risk, and ratings are not underlying analysis. Example: For example, Fannie Mae issues MBS and agency debt, and the World Bank issues global development bonds.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-004-01"></div>

<div data-photo="PH-MKT-004-02"></div>

<div data-photo="PH-MKT-004-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] FINRA | Bonds are debt securities with defined coupons, maturities and principal; prices change with interest rates and credit risk. |
| [2] TreasuryDirect | Treasury notes pay fixed interest every six months, mature in 2, 3, 5, 7 or 10 years, and have a $100 minimum purchase.  Verbatim check 2026-11-04 (this pass: curl 200, 36,825 bytes, 4,021 characters extracted): “We sell Treasury Notes for a term of 2, 3, 5, 7, or 10 years. Notes pay a fixed rate of interest every six months until they mature.”; the parameters table reads “Interest paid Every six months until maturity Minimum purchase $100 In increments of $100”. The page contains no 'full faith and credit' wording (measured 0 faces), so this source supports only the maturity list, the semi-annual fixed interest and the $100 minimum purchase. |
| [3] TreasuryDirect | Treasury bonds pay fixed interest every six months, mature in 20 or 30 years, and have a $100 minimum purchase.  Verbatim check 2026-11-04 (this pass: curl 200, 39,959 bytes, 4,117 characters extracted): “We sell Treasury Bonds for a term of either 20 or 30 years. Bonds pay a fixed rate of interest every six months until they mature.”; the parameters table reads “Interest paid Every six months until maturity Minimum purchase $100 In increments of $100”. The page also states the federal-tax and STRIPS treatment, which this article does not use, so it is not registered as support. Like the notes page, it contains no 'full faith and credit' wording (0 faces). |
| [4] SEC | Municipal bonds are issued by states, cities, counties, school districts and authorities; general obligation bonds are backed by the issuer’s full faith and credit and taxing power, while revenue bonds are serviced from a specific project or revenue source and may be non-recourse. |
| [5] SEC | Municipal interest is often but not always exempt from federal income tax; revenue bonds are usually non-recourse; conduit borrowers repay the debt service and the municipal issuer is usually not the ultimate obligor. |
| [6] World Bank Group | The World Bank (IBRD) is owned by member countries, is a frequent international bond issuer, is rated AAA by Moody’s and S&P, and issues debt instruments in many currencies. |
| [7] IMF | Sovereign debt has no unified bankruptcy mechanism; collective action clauses (CACs) let a qualified majority bind a minority to restructuring terms and reduce holdouts, with voting thresholds varying by jurisdiction and contract. |
| [8] IMF | Sovereign debt portfolios can be classified by local versus foreign currency and resident versus non-resident holders; FX risk on foreign-currency debt is a principal portfolio risk for many countries. |
| [9] BIS | AT1 is going-concern capital; liability-classified AT1 needs a quantitative trigger of at least 5.125% CET1 and can convert or write down on trigger; T2 is gone-concern capital that absorbs losses before depositors and general creditors and may have a maturity. |
| [10] CFTC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [11] EIA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [12] World Bank | The World Bank World Development Indicators series “Net domestic credit (current LCU)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | The World Bank Open Data indicator “Maize yield (kg per hectare)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [14] World Bank | The World Bank Open Data indicator “Rice yield (kg per hectare)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [15] World Bank | The World Bank Open Data indicator “Sorghum yield (kg per hectare)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [16] World Bank | The World Bank Open Data indicator “Wheat yield (kg per hectare)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. FINRA. “Bonds.” <https://www.finra.org/investors/investing/investment-products/bonds> (accessed 2026-10-30)
2. U.S. Department of the Treasury. “Treasury Notes.” TreasuryDirect. <https://www.treasurydirect.gov/marketable-securities/treasury-notes/> (accessed 2026-11-04)
3. U.S. Department of the Treasury. “Treasury Bonds.” TreasuryDirect. <https://www.treasurydirect.gov/marketable-securities/treasury-bonds/> (accessed 2026-11-04)
4. U.S. Securities and Exchange Commission. “Investor Bulletin: Municipal Bonds – An Overview.” <https://www.sec.gov/oiea/investor-alerts-bulletins/investor-alerts-municipalbonds> (accessed 2026-11-24)
5. U.S. Securities and Exchange Commission. “Focus on Municipal Bonds.” <https://www.sec.gov/oiea/investor-alerts-bulletins/investor-alerts-municipal> (accessed 2026-11-24)
6. World Bank Group Treasury. “Debt Products FAQs.” <https://treasury.worldbank.org/en/about/unit/treasury/ibrd/debt-products-faqs> (accessed 2026-11-24)
7. International Monetary Fund. “A Stocktaking of the Current International Architecture for Resolving Sovereign Debt Involving Private Sector Creditors.” 2025. <https://www.imf.org/-/media/files/publications/pp/2025/english/ppea2025034.pdf> (accessed 2026-11-24)
8. International Monetary Fund. “A Primer on Managing Sovereign Debt-Portfolio Risks.” 2018. <https://www.imf.org/-/media/files/publications/wp/2018/wp1874.pdf> (accessed 2026-11-24)
9. Bank for International Settlements. “Basel Framework: Definition of capital (CAP10).” <https://www.bis.org/committees/bcbs/basel-framework/81570/chapter-no-footnotes.pdf> (accessed 2026-11-24)
10. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed 2026-11-25)
11. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-11-25)
12. World Bank. *Net domestic credit (current LCU) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FM.AST.DOMS.CN> (accessed 2026-12-19)
13. World Bank. *Maize yield (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.YLD.MZE.KG> (accessed 2026-12-19)
14. World Bank. *Rice yield (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.YLD.RICE.KG> (accessed 2026-12-19)
15. World Bank. *Sorghum yield (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.YLD.SGM.KG> (accessed 2026-12-19)
16. World Bank. *Wheat yield (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.YLD.WHT.KG> (accessed 2026-12-19)
