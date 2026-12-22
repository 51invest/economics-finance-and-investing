---
lang: en
title: 'Monetary Policy Transmission: Interest-Rate, Credit and Balance-Sheet Channels'
slug: monetary-policy-transmission-channels-and-lags
summary: >-
  Monetary policy does not attach the policy rate directly to every borrower. It
  travels through funding cost, credit conditions, asset prices, the exchange
  rate and expectations to spending and inflation. Transmission is lagged, leaky
  and weakened by fixed-rate debt, bank capital and supply shocks.
---


> By the end of this article, you can decompose a rate hike from the policy rate to firm interest, household cash flow and aggregate demand, compare the lags and conditions of five channels, and explain why a 200 basis point hike is not an immediate 2% demand cut.

## Definition

**Monetary policy transmission** is the process by which a central bank's policy rate or balance-sheet action changes financial conditions, credit, asset prices, the exchange rate and expectations, and then affects consumption, investment, output and inflation [1]. Common channels include:

- **Interest-rate channel**: the policy rate changes market rates and borrowing costs, affecting durables, housing and business investment.
- **Credit channel**: bank funding cost, risk appetite and lending standards change the credit available to firms, especially small and medium enterprises.
- **Balance-sheet channel**: rates and asset prices change collateral value, net worth and cash flow, amplifying or dampening financing capacity.
- **Exchange-rate channel**: interest differentials and capital flows change the currency, import prices and export demand.
- **Expectations and communication channel**: households and firms change saving, pricing and investment plans when they revise expectations about future rates, inflation and the policy stance [2].

These channels are not separate switches. They are links in one chain. The policy rate is the starting point, not the destination. A central bank changes reserves and credit conditions through open market operations, reserve requirements and rate tools, but those operations reach borrowers only after passing through banks and financial markets [3].

## Intuition

The central bank lifts the policy rate from 2% to 4%. One variable moves by 2 percentage points, but bank funding is not only the central bank: part is deposits, part is wholesale funding. Deposit rates may pass through only half; wholesale funding almost fully. If 60% is deposits and 40% is wholesale, bank funding cost rises by about `0.6 × 100 + 0.4 × 200 = 140` basis points.

The bank passes 140 basis points to loans, and a floating-rate business loan rises from 5% to 6.4%. A CNY 1 million loan costs CNY 14,000 more in interest per year. A CNY 2 million floating mortgage costs CNY 28,000 more. Cash flow tightens, firms delay equipment investment and households cut discretionary spending; demand falls only gradually.

The chain takes time. Contracts reprice, banks approve loans, households revise budgets and firms re-plan investment. BIS research stresses that borrowing rates rise quickly after tightening, while aggregate demand and financial stress take longer to materialise, with balance sheets and supply shocks shaping the effect [2].

## Formal expression

Let the policy-rate change be `Δi`, the pass-through from policy rate to bank funding cost `β_f`, and the pass-through from funding cost to lending rate `β_l`. The borrower rate changes approximately as:

`Δr_borrow ≈ β_l × β_f × Δi + Δspread`

where `Δspread` is the change in risk and liquidity premia. If `β_l = β_f = 1`, a 200 basis point policy hike passes fully to borrowers. If banks absorb part and risk premia fall, actual pass-through may be only 100–140 basis points.

For a floating-rate loan of principal `L`, annual interest changes by:

`Δinterest = L × Δr_borrow`

Let `β_y` be the sensitivity of aggregate demand to the real rate. A rough output effect is:

`ΔY ≈ −β_y × Δr_real`

where `Δr_real = Δr_borrow − Δπ_expected`. If the nominal rate rises 140 basis points and expected inflation falls 50 basis points, the real rate rises 190 basis points; if `β_y` is 0.3% of output per 100 basis points, the rough effect is 0.57% of output. This is a teaching illustration, not a policy forecast.

Transmission also has a lag distribution. Let `w(t)` be the share of transmission realised in quarter `t`, with `Σw(t) = 1`. If only 30% arrives in the first two quarters, 60% by four quarters and 90% by eight, the same policy change produces different cash-flow pressure at different times.

## When it applies

1. **Rates can adjust.** A high share of long fixed-rate loans slows transmission to existing debt; a high share of floating-rate debt transmits faster but concentrates the shock.
2. **Banks are willing to lend.** When bank capital is adequate and funding stable, the credit channel works. When capital is thin or deposits leave, banks cut lending volume and standards.
3. **Households and firms have buffers.** Cash, savings and refinancing capacity absorb rate rises; highly levered, low-saving sectors are more sensitive to the same hike.
4. **Supply shocks do not dominate.** If inflation comes mainly from energy, food or supply bottlenecks, raising rates may weaken demand without fixing the source and may hurt output first.
5. **Expectations are anchored.** When households and firms believe inflation will return to target, transmission is smoother; if expectations de-anchor, the same rate change may need a larger move.
6. **Open-economy conditions are manageable.** Exchange rates, capital flows and foreign rates can offset or amplify domestic policy; fixed-exchange-rate or high external-debt economies transmit differently.

## Worked example

The policy rate rises from 2.0% to 4.0%, so `Δi = 200` basis points. Bank funding is 60% deposits and 40% wholesale; deposit rates pass through 50%, wholesale funding 100%. The funding-cost change is:

`Δfunding = 0.6 × 0.5 × 200 + 0.4 × 1.0 × 200 = 60 + 80 = 140` basis points.

The bank passes all 140 basis points to floating loan rates, so the loan rate rises from 5.0% to 6.4%. A CNY 1 million business loan rises from CNY 50,000 to CNY 64,000 in annual interest, CNY 14,000 more. A CNY 2 million mortgage rises from CNY 100,000 to CNY 128,000, CNY 28,000 more.

If only 30% of mortgages reprice within a year, the first-year cash-flow hit is `0.3 × 28,000 = CNY 8,400`; the other 70% reprice over later years. If the bank also raises the risk premium by 20 basis points, the borrower rate becomes 6.6% and the business loan pays CNY 16,000 more. If an energy shock raises inflation at the same time, the real rate may fall and the demand compression is weakened.

These are teaching assumptions, not real bank or household data.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-mpt-mech-title fig-mpt-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mpt-mech-title">The chain from the policy rate to demand and inflation</title>
    <desc id="fig-mpt-mech-desc">A 200 basis point policy-rate hike first changes bank funding cost and market rates, then credit conditions, asset prices, the exchange rate and expectations, and finally consumption, investment, output and inflation. Arrows show order, not instant causation. Teaching diagram.</desc>
    <rect x="14" y="48" width="104" height="76" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="28" y="72" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Policy rate</text>
    <text x="28" y="94" font-size="10" fill="var(--muted)" font-family="inherit">+200bp</text>
    <text x="28" y="112" font-size="10" fill="var(--muted)" font-family="inherit">start, not destination</text>
    <rect x="136" y="48" width="104" height="76" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="150" y="72" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Funding cost</text>
    <text x="150" y="94" font-size="10" fill="var(--muted)" font-family="inherit">deposits 60% / wholesale 40%</text>
    <text x="150" y="112" font-size="10" fill="var(--muted)" font-family="inherit">weighted +140bp</text>
    <rect x="258" y="48" width="104" height="76" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="272" y="72" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Financial conditions</text>
    <text x="272" y="94" font-size="10" fill="var(--muted)" font-family="inherit">loan rates, credit standards</text>
    <text x="272" y="112" font-size="10" fill="var(--muted)" font-family="inherit">asset prices, FX</text>
    <rect x="380" y="48" width="66" height="76" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="392" y="72" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Demand</text>
    <text x="392" y="94" font-size="10" fill="var(--muted)" font-family="inherit">consumption, investment</text>
    <text x="392" y="112" font-size="10" fill="var(--muted)" font-family="inherit">→ inflation</text>
    <line x1="118" y1="86" x2="136" y2="86" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="240" y1="86" x2="258" y2="86" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="362" y1="86" x2="380" y2="86" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="158" width="204" height="110" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="182" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Amplifiers</text>
    <text x="28" y="206" font-size="10" fill="var(--muted)" font-family="inherit">floating rates, low cash buffers</text>
    <text x="28" y="228" font-size="10" fill="var(--muted)" font-family="inherit">collateral falls, thin bank capital</text>
    <text x="28" y="250" font-size="10" fill="var(--muted)" font-family="inherit">de-anchored expectations, FX depreciation</text>
    <rect x="232" y="158" width="214" height="110" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="246" y="182" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Dampeners</text>
    <text x="246" y="206" font-size="10" fill="var(--muted)" font-family="inherit">long fixed rates, high savings buffers</text>
    <text x="246" y="228" font-size="10" fill="var(--muted)" font-family="inherit">stable bank funding, lower risk premia</text>
    <text x="246" y="250" font-size="10" fill="var(--muted)" font-family="inherit">supply shock, lower foreign rates</text>
  </svg>
  <figcaption>Figure 1: the transmission chain. The policy rate first changes bank funding and financial conditions, then credit, asset prices, FX and expectations, and finally demand and inflation; amplifiers and dampeners coexist. Teaching diagram.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mpt-pass-title fig-mpt-pass-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mpt-pass-title">Pass-through of a 200 basis point policy move</title>
    <desc id="fig-mpt-pass-desc">The policy rate rises 200 basis points. Deposits are 60% of funding with 50% pass-through, contributing 60 basis points; wholesale funding is 40% with 100% pass-through, contributing 80 basis points; weighted funding cost rises 140 basis points. A CNY 1 million loan costs CNY 14,000 more a year, and a CNY 2 million mortgage CNY 28,000 more. Teaching example.</desc>
    <text x="20" y="28" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Policy +200bp → funding +140bp → loan rate +140bp</text>
    <line x1="60" y1="220" x2="420" y2="220" stroke="var(--border)" stroke-width="1.2"></line>
    <rect x="80" y="150" width="96" height="70" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <rect x="196" y="110" width="96" height="110" fill="var(--accent)" opacity="0.82"></rect>
    <rect x="312" y="90" width="96" height="130" fill="var(--surface)" stroke="var(--border)"></rect>
    <g fill="var(--text)" font-size="10" font-family="inherit" text-anchor="middle">
      <text x="128" y="142">Deposits 60%</text>
      <text x="128" y="164">β=0.5</text>
      <text x="128" y="184">+60bp</text>
      <text x="244" y="102">Wholesale 40%</text>
      <text x="244" y="124">β=1.0</text>
      <text x="244" y="144">+80bp</text>
      <text x="360" y="82">Total +140bp</text>
      <text x="360" y="108">loan 5.0%→6.4%</text>
      <text x="360" y="132">CNY 1m loan +CNY 14k/yr</text>
      <text x="360" y="156">CNY 2m mortgage +CNY 28k/yr</text>
    </g>
    <text x="60" y="246" font-size="10" fill="var(--muted)" font-family="inherit">Funding cost (bp)</text>
    <text x="60" y="270" font-size="10" fill="var(--muted)" font-family="inherit">Teaching assumptions: 60% deposits, 40% wholesale; no risk-premium change.</text>
  </svg>
  <figcaption>Figure 2: pass-through of a 200 basis point policy move. Different pass-through coefficients for deposits and wholesale funding produce a 140 basis point funding-cost rise, then a loan and cash-flow effect. Teaching numbers.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mpt-channels-title fig-mpt-channels-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-mpt-channels-title">Lags and key conditions of five transmission channels</title>
    <desc id="fig-mpt-channels-desc">The interest-rate channel works through borrowing costs for durables, housing and investment; the credit channel through bank lending standards and SME credit; the balance-sheet channel through collateral and net worth; the exchange-rate channel through import prices and export demand; the expectations channel through communication and pricing. Lags and conditions differ. Teaching comparison.</desc>
    <rect x="14" y="38" width="432" height="34" rx="6" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="24" y="60" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Channel</text>
    <text x="130" y="60" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">What it reaches</text>
    <text x="280" y="60" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Lag / key condition</text>
    <rect x="14" y="80" width="432" height="44" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="106" font-size="10" fill="var(--text)" font-family="inherit">Interest rate</text><text x="130" y="106" font-size="10" fill="var(--muted)" font-family="inherit">borrowing cost, durables, housing, investment</text><text x="280" y="106" font-size="10" fill="var(--muted)" font-family="inherit">fast–medium; floating-rate share</text>
    <rect x="14" y="132" width="432" height="44" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="158" font-size="10" fill="var(--text)" font-family="inherit">Credit</text><text x="130" y="158" font-size="10" fill="var(--muted)" font-family="inherit">bank lending, standards, SMEs</text><text x="280" y="158" font-size="10" fill="var(--muted)" font-family="inherit">medium; bank capital and deposits</text>
    <rect x="14" y="184" width="432" height="44" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="210" font-size="10" fill="var(--text)" font-family="inherit">Balance sheet</text><text x="130" y="210" font-size="10" fill="var(--muted)" font-family="inherit">collateral, net worth, cash flow</text><text x="280" y="210" font-size="10" fill="var(--muted)" font-family="inherit">medium–slow; leverage and asset prices</text>
    <rect x="14" y="236" width="432" height="44" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="262" font-size="10" fill="var(--text)" font-family="inherit">Exchange rate</text><text x="130" y="262" font-size="10" fill="var(--muted)" font-family="inherit">import prices, exports, FX debt</text><text x="280" y="262" font-size="10" fill="var(--muted)" font-family="inherit">fast; openness and capital flows</text>
    <rect x="14" y="288" width="432" height="28" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="307" font-size="10" fill="var(--text)" font-family="inherit">Expectations</text><text x="130" y="307" font-size="10" fill="var(--muted)" font-family="inherit">pricing, wages, saving, investment</text><text x="280" y="307" font-size="10" fill="var(--muted)" font-family="inherit">slow; credibility and communication</text>
  </svg>
  <figcaption>Figure 3: comparison of five channels. Interest-rate and exchange-rate channels are usually faster; credit and balance-sheet channels depend on financial structure; expectations depend most on credibility. Teaching classification, not a precise lag table.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mpt-boundary-title fig-mpt-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-mpt-boundary-title">Six checks for the strength of transmission</title>
    <desc id="fig-mpt-boundary-desc">Check floating-rate debt share, household cash buffers, bank capital and funding, the source of inflation, anchored expectations and the foreign-rate environment. A change in any one can make the same 200 basis point move produce a different demand effect. Teaching checklist.</desc>
    <rect x="14" y="38" width="432" height="40" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="63" font-size="10.5" fill="var(--text)" font-family="inherit">1. High floating-rate debt? Yes → fast transmission, concentrated shock</text>
    <rect x="14" y="88" width="432" height="40" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="113" font-size="10.5" fill="var(--text)" font-family="inherit">2. Household cash buffers? Yes → slower spending response</text>
    <rect x="14" y="138" width="432" height="40" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="163" font-size="10.5" fill="var(--text)" font-family="inherit">3. Bank capital and funding stable? Tight → credit channel amplifies</text>
    <rect x="14" y="188" width="432" height="40" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="213" font-size="10.5" fill="var(--text)" font-family="inherit">4. Demand or supply inflation? Supply → rate hikes weaken demand only</text>
    <rect x="14" y="238" width="432" height="40" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="263" font-size="10.5" fill="var(--text)" font-family="inherit">5. Expectations anchored? No → the same move needs more force</text>
    <rect x="14" y="288" width="432" height="28" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="307" font-size="10.5" fill="var(--text)" font-family="inherit">6. Lower foreign rates? Yes → capital inflows and currency strength dampen</text>
  </svg>
  <figcaption>Figure 4: the boundary of transmission strength. Debt structure, cash buffers, bank capital, inflation source, expectations and foreign rates all change the effect of the same hike; teaching checklist, not a forecasting model.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-039-lending-rate-5-en-t wbf-eco-039-lending-rate-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-039-lending-rate-5-en-t">Lending interest rate: five emerging economies (1997–2022)</title>
<desc id="wbf-eco-039-lending-rate-5-en-d">World Bank annual lending interest rate series; complete annual observations for five countries from 1997 to 2022 (26 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,205.4 57.2,209.7 72.4,210.7 87.6,210.7 102.8,210.7 118.0,211.7 133.2,211.7 148.4,211.2 163.6,211.2 178.8,210.2 194.0,207.6 209.2,211.7 224.4,211.7 239.6,210.8 254.8,209.3 270.0,210.4 285.2,210.4 300.4,211.2 315.6,213.6 330.8,213.6 346.0,213.6 361.2,213.6 376.4,213.6 391.6,213.6 406.8,213.6 422.0,213.6"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,195.4 57.2,196.0 72.4,197.9 87.6,198.4 102.8,198.8 118.0,199.1 133.2,200.0 148.4,201.0 163.6,201.3 178.8,200.5 194.0,197.0 209.2,196.4 224.4,198.6 239.6,205.9 254.8,202.4 270.0,201.6 285.2,202.2 300.4,202.3 315.6,202.7 330.8,203.4 346.0,203.7 361.2,203.8 376.4,203.8 391.6,204.4 406.8,205.3 422.0,205.5"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,72.3 57.2,56.7 72.4,68.0 87.6,113.2 102.8,111.7 118.0,101.6 133.2,93.6 148.4,116.8 163.6,115.9 178.8,124.7 194.0,138.3 209.2,131.5 224.4,136.5 239.6,145.4 254.8,137.9 270.0,151.8 285.2,169.5 300.4,160.7 315.6,137.8 330.8,122.2 346.0,132.1 361.2,147.1 376.4,150.2 391.6,166.3 406.8,164.5 422.0,146.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,180.2 57.2,160.4 72.4,169.0 87.6,186.6 102.8,186.4 118.0,185.7 133.2,189.5 148.4,194.9 163.6,195.0 178.8,191.3 194.0,195.4 209.2,195.9 224.4,194.2 239.6,196.5 254.8,198.2 270.0,199.3 285.2,199.6 300.4,197.8 315.6,197.7 330.8,199.1 346.0,200.7 361.2,201.7 376.4,202.1 391.6,203.6 406.8,204.8 422.0,205.6"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,179.5 57.2,171.5 72.4,176.5 87.6,189.5 102.8,197.4 118.0,206.2 133.2,208.5 148.4,207.7 163.6,203.3 178.8,207.5 194.0,207.4 209.2,205.2 224.4,208.4 239.6,211.8 254.8,212.5 270.0,212.9 285.2,213.7 300.4,215.1 315.6,215.3 330.8,212.8 346.0,207.9 361.2,206.5 376.4,205.8 391.6,209.8 406.8,212.5 422.0,206.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">93 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-3.2 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1997</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2022</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">India</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Brazil</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Indonesia</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Mexico</text>
</svg>
  <figcaption>Figure 5: Lending interest rate: five emerging economies (1997–2022). Unit: %; sample: 5 countries, complete annual series from 1997 to 2022, 26 annual observations (China, India, Brazil, Indonesia, Mexico); Source: World Bank Open Data (FR.INR.LEND), see source [13]; reproducible data table: docs/data-verification/wb-eco-039-lending-rate.csv.</figcaption>
</figure>

## Common mistakes

**“A 200 basis point policy hike raises every borrowing cost by 200 basis points.”** Only with full pass-through and immediate repricing. Deposits, wholesale funding, risk premia and fixed-rate contracts all change the result.

**“Rate hikes lower inflation immediately.”** Transmission is lagged, and energy or supply shocks change the real rate. Policy rates affect financial conditions first, then demand and inflation, often over quarters or years.

**“The credit channel is just whether banks feel like lending.”** It also depends on bank capital, deposit stability, collateral value and borrower cash flow. A bank that does not lend may be capital-constrained, not unwilling.

**“Currency appreciation always means tightening.”** Appreciation lowers import prices but also weakens exports; the net effect depends on openness, export pricing and foreign-currency liabilities.

**“Communication can replace the policy rate.”** Communication can speed transmission, but it cannot permanently replace the real policy rate; when credibility falls, the expectations channel can amplify shocks.

### Decision sheet: Monetary policy transmission chain, Five channels and lags and Boundaries of transmission strength on one table

This sheet does not repeat the definition of “Monetary Policy Transmission: Interest-Rate, Credit and Balance-Sheet Channels”. It puts “Monetary policy transmission chain”, “Five channels and lags” and “Boundaries of transmission strength” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in Monetary policy transmission chain would move Boundaries of transmission strength? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of Monetary policy transmission chain first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between Monetary policy transmission chain and Five channels and lags? ““A 200 basis point policy hike raises every borrowing cost by 200 basis points.”” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from Five channels and lags to Boundaries of transmission strength. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-039: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-039: Write the refutation. If Monetary policy transmission chain rises and Boundaries of transmission strength does not move as expected, Five channels and lags may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-039: Bring the institution back. Monetary policy transmission chain is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-039: If only one line can survive, keep the threshold for Boundaries of transmission strength: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-039: This sheet is not a one-off exercise. Whenever a new number appears, return to the Monetary policy transmission chain or Boundaries of transmission strength cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-039: When archiving the sheet for “Monetary Policy Transmission: Interest-Rate, Credit and Balance-Sheet Channels”, write the Monetary policy transmission chain and Boundaries of transmission strength headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-039: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Related

- **ECO-019 Monetary Policy Transmission** covers tools, goals and aggregate demand; this article separates five channels, pass-through coefficients and lags.
- **FIN-005 Central Bank Balance Sheets** explains how central-bank balance-sheet changes alter reserves, collateral and term premia, the financial-structure layer of transmission.
- **ECO-020 Fiscal Policy and the Multiplier** matters because fiscal expansion and monetary tightening can offset each other; stimulus effects require reading the monetary stance too.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Concept check: which variables do the interest-rate and credit channels use to reach firms? Which is more sensitive for small and medium enterprises?
2. Calculation: the policy rate rises 150 basis points; deposits are 50% of funding with 40% pass-through, wholesale is 50% with 100% pass-through. How much does bank funding cost rise, and how much more annual interest does a CNY 1 million loan pay?
3. Boundary: 80% of household mortgages are 10-year fixed rate and bank capital is strong. Why might first-year demand respond weakly to a 200 basis point hike?
4. In 100 words, state the core metric in "Monetary policy transmission: interest rate, credit and balance sheet channels", including its denominator and unit.
5. Write "Monetary policy transmission chain" and "Five channels and lags" as observable variables and name the time gap between them.
6. Find one rule change in "Boundaries of transmission strength" and explain how it changes sample coverage.
7. In "Monetary Policy Transmission: Interest-Rate, Credit and Balance-Sheet Channels": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Monetary Policy Transmission: Interest-Rate, Credit and Balance-Sheet Channels": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Monetary Policy Transmission: Interest-Rate, Credit and Balance-Sheet Channels": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. In "Monetary Policy Transmission: Interest-Rate, Credit and Balance-Sheet Channels": **Source comparison.** Compare source [1], Monetary Policy: What Are Its Goals? How Does It Work?, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
11. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "Monetary policy transmission chain" really supports the sentence, and one checks whether a counterfactual is falsifiable.
12. **Source check (advanced).** In "Monetary Policy Transmission: Interest-Rate, Credit and Balance-Sheet Channels", which claim does registered core source [1] ("Monetary Policy: What Are Its Goals? How Does It Work?") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: ECO-019 Monetary Policy Transmission covers tools, goals and aggregate demand; this article separates five channels, pass-through coefficients and lags. Using the core concepts of "Monetary Policy Transmission: Interest-Rate, Credit and Balance-Sheet Channels", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is Board of Governors of the Federal Reserve System, "Monetary Policy: What Are Its Goals? How Does It Work?" (https://www.federalreserve.gov/monetarypolicy/monetary-policy-what-are-its-goals-how-does-it-work.htm, accessed 2026-11-23), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: ECO-019 Monetary Policy Transmission covers tools, goals and aggregate demand; this article separates five channels, pass-through coefficients and lags. In light of the article's core idea: Monetary policy transmission is the process by which a central bank's policy rate or balance-sheet action changes financial conditions, credit, asset prices, the exchange rate and expectati… Also state the boundary or counterexample: Rates can adjust.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-039-01"></div>

<div data-photo="PH-ECO-039-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | Used to check that the policy rate affects household and business spending, and thus aggregate demand and inflation, through interest rates, asset prices, exchange rates, credit conditions and expectations; numbers are teaching examples. |
| [2] Bank for International Settlements | Used to check that borrowing rates, aggregate demand and financial stress move at different speeds after tightening, and that balance sheets and supply shocks shape transmission; the text cites no unverified specific statistic. |
| [3] OpenStax | Used to check the basic mechanisms through which central banks change reserves and credit conditions via open market operations, reserve requirements and rate tools; the text does not treat one tool as the only channel. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Domestic credit to private sector (% of GDP)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “External balance on goods and services (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “External balance on goods and services (current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “External balance on goods and services (constant LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Women who believe a husband is justified in beating his wife (any of five reasons) (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Number of under-five deaths” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | Used to show long-run levels and volatility of bank lending rates as the price background for the cost-of-funds channel; the series is a quoted rate for prime borrowers and not the effective cost for every borrower. |

## Sources

1. Board of Governors of the Federal Reserve System, *Monetary Policy: What Are Its Goals? How Does It Work?* https://www.federalreserve.gov/monetarypolicy/monetary-policy-what-are-its-goals-how-does-it-work.htm
2. Bank for International Settlements, *Annual Economic Report 2024, II. Monetary policy in the 21st century: lessons learned and challenges ahead*. https://www.bis.org/publications/aer-2024/monetary-policy-21st-century-lessons-learned-challenges-ahead
3. OpenStax, *Principles of Economics 3e*, 28.3 How a Central Bank Executes Monetary Policy. https://openstax.org/books/principles-economics-3e/pages/28-3-how-a-central-bank-executes-monetary-policy
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Domestic credit to private sector (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FS.AST.PRVT.GD.ZS> (accessed 2026-12-19)
8. World Bank. *External balance on goods and services (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.RSB.GNFS.CD> (accessed 2026-12-19)
9. World Bank. *External balance on goods and services (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.RSB.GNFS.CN> (accessed 2026-12-19)
10. World Bank. *External balance on goods and services (constant LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.RSB.GNFS.KN> (accessed 2026-12-19)
11. World Bank. *Women who believe a husband is justified in beating his wife (any of five reasons) (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SG.VAW.REAS.ZS> (accessed 2026-12-19)
12. World Bank. *Number of under-five deaths — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.DTH.MORT> (accessed 2026-12-19)
13. World Bank. *World Bank Open Data indicator FR.INR.LEND: Lending interest rate (%)*. World Bank. <https://data.worldbank.org/indicator/FR.INR.LEND> (accessed 2026-12-21)
