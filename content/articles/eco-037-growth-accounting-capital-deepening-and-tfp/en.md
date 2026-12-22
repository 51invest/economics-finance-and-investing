---
lang: en
title: 'Growth Accounting: Capital Deepening, Human Capital and TFP'
slug: growth-accounting-capital-deepening-and-tfp
summary: >-
  Growth accounting splits output growth into capital, labour, human capital and
  total factor productivity. It answers whether growth comes mainly from more
  inputs or from using inputs more efficiently, but it cannot treat the TFP
  residual as pure technological progress; measurement error, utilization,
  allocation and rents all sit inside it.
---


> By the end of this article, you can decompose an economy's output growth, judge how much comes from capital deepening versus TFP, and explain why “TFP rose” is not a conclusion to make casually.

## Definition

**Growth accounting** decomposes output growth into the contributions of measured inputs and a residual. **Capital deepening** means more capital per worker. **Human capital** is the education, skills and health of workers. **Total factor productivity (TFP)** is the part of output growth not explained by measured inputs, often called the “residual”.

TFP is not a synonym for technology. It includes technological change but also organization, scale effects, resource allocation, capacity utilization, measurement error and unobserved inputs [1].

## Intuition

Suppose an economy's output grows 5%, the capital stock grows 6%, labour input grows 1% and capital's compensation share is 0.4. The capital contribution is `0.4 × 6% = 2.4%`, the labour contribution is `0.6 × 1% = 0.6%`, and together they explain 3.0%. The remaining 2.0% is the TFP contribution.

That 2.0% may come from better equipment, better management, workers moving from low- to high-productivity sectors, or merely from capacity utilization recovering from a trough or a change in statistical conventions. Growth accounting gives a list of sources, not a causal verdict.

## Formal expression

In its simplest form, output growth `g_Y` is:

`g_Y = α g_K + (1 − α) g_L + g_A`

where `α` is capital's compensation share, `g_K` is capital growth, `g_L` is labour growth and `g_A` is TFP growth.

With human capital:

`g_Y = α g_K + β g_H + (1 − α − β) g_L + g_A`

where `g_H` is human capital growth and `β` is its compensation share. Writing output per worker as `y = Y/L` and capital per worker as `k = K/L` gives:

`g_y = α g_k + g_A`

This is the capital-deepening form: growth in output per worker equals the capital-deepening contribution plus the TFP contribution.

## When it applies

1. **Factor shares must reflect costs.** `α` and `β` usually come from labour and capital compensation shares in national income; self-employment income, implicit rents and depreciation treatment change the shares [2].
2. **Inputs and output must share a boundary.** Capital stock, labour hours, human capital quality and value added must cover the same sector and period.
3. **TFP is a residual, not an observation.** Unmeasured inputs, measurement error and utilization changes all enter the residual [1].
4. **Separate short-run utilization.** In a recession, idle labour and capital can make TFP look lower; in a recovery, higher utilization can make it look higher.
5. **Do not turn accounting into causation.** A large capital contribution does not prove that capital “caused” growth; investment, technology and institutions may move together.

## Problem

Growth accounting answers a calculable question: over a period, how much output growth comes from capital accumulation, how much from labour and human capital, and how much from a TFP residual that measured inputs cannot explain. It does not answer why TFP changed; that requires growth theory, institutional analysis and causal identification.

## Inputs and data

The method needs value added, capital stock, labour hours, human capital and factor compensation shares for the same sector and period. Output and inputs must be price-adjusted; the capital stock must state its depreciation method; labour must distinguish persons from hours; human capital must state whether it uses years of schooling, quality or skills. Results from different source definitions and base years are not directly comparable [2].

## Assumptions

Standard accounting assumes factors are paid their marginal product, technology is stable over the period and the residual is not strongly correlated with inputs. With monopoly, subsidies, externalities, hidden capital or unmeasured labour, factor shares depart from marginal contributions and the residual absorbs those factors. The result is a decomposition under stated shares and definitions, not a natural law.

## Steps

1. Calculate growth rates for output, capital, labour and human capital.
2. Obtain capital, labour and human capital compensation shares and check their stability.
3. Multiply each share by the corresponding growth rate to obtain input contributions.
4. Subtract input contributions from output growth to obtain the TFP residual.
5. Change shares, base years and utilization assumptions as a sensitivity check.

## Interpreting results

A large TFP contribution may mean better technology, organization or allocation, or a large measurement residual. Negative TFP may mean technological retreat, but it may also mean falling utilization in a recession, capital misallocation or a change in statistical definitions [1]. A large capital contribution means more capital accumulation, not necessarily a high return; read it together with marginal capital output and investment returns.

## Failure conditions

The result breaks down when factor shares move sharply, inputs are unmeasured, capacity utilization swings, data definitions change or price adjustment is inconsistent. Comparing two economies with different definitions directly is also a common failure.

## Reproduction and verification

Fix the data version, formula, share sources and price base; publish every intermediate result; vary the capital share by 0.05 and check whether the ranking of TFP contributions flips; when comparing with official TFP estimates, compare only the same sector and period definitions [1][2].

## Worked example

Suppose two economies, with a capital share of `α = 0.4` and a labour share of 0.6 (teaching assumptions):

| Economy | Output growth | Capital growth | Labour growth | Capital contribution | Labour contribution | TFP contribution |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 5.0% | 6.0% | 1.0% | 2.4% | 0.6% | 2.0% |
| B | 3.0% | 7.0% | 2.0% | 2.8% | 1.2% | -1.0% |

More than half of A's growth comes from TFP. B's capital and labour contributions sum to 4.0%, but TFP is -1.0%, so more input did not translate fully into more output. B may have falling utilization, poor capital allocation, measurement error or an unobserved negative shock. It is not enough to say “B did not invest enough”; B invested a lot, but efficiency retreated.

In per-worker terms, if A's capital deepening `g_k = 4%` and `α = 0.4`, the capital-deepening contribution is 1.6%. With per-worker output growth of 2.4%, TFP contributes 0.8%. The World Bank's GDP per capita growth indicator uses a related “per person” convention and can be used for comparison, but base years and price adjustment must match [3]. A's per-worker growth therefore comes more from capital deepening than from TFP.

All numbers are teaching assumptions, not real economy data.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-growth-waterfall-title-en fig-growth-waterfall-desc-en" viewBox="0 0 440 300" width="100%">
    <title id="fig-growth-waterfall-title-en">Growth accounting decomposition: where 5% output growth comes from</title>
    <desc id="fig-growth-waterfall-desc-en">Capital growth of 6% times a capital share of 0.4 contributes 2.4 percentage points; labour growth of 1% times a labour share of 0.6 contributes 0.6 points; the two sum to 3.0 points, leaving 2.0 points for TFP. Teaching assumptions.</desc>
    <line x1="58" y1="230" x2="410" y2="230" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="78" y="112" width="54" height="118" rx="4" fill="var(--accent)" opacity="0.82"></rect>
    <rect x="152" y="200" width="54" height="30" rx="4" fill="var(--accent)" opacity="0.6"></rect>
    <rect x="226" y="82" width="54" height="148" rx="4" fill="var(--gold)" opacity="0.8"></rect>
    <text x="105" y="104" text-anchor="middle" font-size="10.5" fill="var(--text)" font-family="inherit">2.4%</text>
    <text x="179" y="192" text-anchor="middle" font-size="10.5" fill="var(--text)" font-family="inherit">0.6%</text>
    <text x="253" y="74" text-anchor="middle" font-size="10.5" fill="var(--text)" font-family="inherit">2.0%</text>
    <g fill="var(--muted)" font-size="10.5" font-family="inherit" text-anchor="middle">
      <text x="105" y="248">capital</text>
      <text x="105" y="264">6% × 0.4</text>
      <text x="179" y="248">labour</text>
      <text x="179" y="264">1% × 0.6</text>
      <text x="253" y="248">TFP</text>
      <text x="253" y="264">residual</text>
    </g>
    <text x="20" y="28" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit">output growth 5.0% = 2.4% + 0.6% + 2.0%</text>
    <text x="310" y="154" font-size="11" fill="var(--gold)" font-family="inherit">total 5.0%</text>
    <line x1="300" y1="168" x2="300" y2="230" stroke="var(--border)" stroke-width="1"></line>
  </svg>
  <figcaption>Figure 1: the mechanism of growth accounting. Capital contributes 2.4 points, labour 0.6 points and the TFP residual 2.0 points; teaching assumptions, units are percentage points.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-growth-compare-title-en fig-growth-compare-desc-en" viewBox="0 0 440 300" width="100%">
    <title id="fig-growth-compare-title-en">A and B: a comparison of growth sources</title>
    <desc id="fig-growth-compare-desc-en">A grows 5.0%, with capital 2.4, labour 0.6 and TFP 2.0 points. B grows 3.0%, with capital 2.8, labour 1.2 and TFP −1.0 points. Two stacked bars show the difference between inputs and efficiency; teaching assumptions.</desc>
    <line x1="70" y1="220" x2="410" y2="220" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="108" y="112" width="70" height="108" rx="4" fill="var(--accent)" opacity="0.82"></rect>
    <rect x="108" y="193" width="70" height="27" rx="4" fill="var(--accent)" opacity="0.55"></rect>
    <rect x="108" y="84" width="70" height="28" rx="4" fill="var(--gold)" opacity="0.82"></rect>
    <rect x="274" y="94" width="70" height="126" rx="4" fill="var(--accent)" opacity="0.82"></rect>
    <rect x="274" y="166" width="70" height="54" rx="4" fill="var(--accent)" opacity="0.55"></rect>
    <rect x="274" y="220" width="70" height="45" rx="4" fill="var(--critical)" opacity="0.55"></rect>
    <g fill="var(--text)" font-size="10.5" font-family="inherit" text-anchor="middle">
      <text x="143" y="76">TFP 2.0</text>
      <text x="143" y="106">capital 2.4</text>
      <text x="143" y="188">labour 0.6</text>
      <text x="309" y="88">capital 2.8</text>
      <text x="309" y="160">labour 1.2</text>
      <text x="309" y="210">TFP −1.0</text>
      <text x="143" y="242">A: 5.0%</text>
      <text x="309" y="242">B: 3.0%</text>
    </g>
    <text x="20" y="28" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit">more inputs do not guarantee more output</text>
    <text x="70" y="268" font-size="10" fill="var(--muted)" font-family="inherit">stacked bars in percentage points; TFP is a residual; teaching assumptions</text>
  </svg>
  <figcaption>Figure 2: comparison of A and B. A's TFP contributes 2.0 points, B's −1.0 point; B uses more input but loses efficiency. Teaching assumptions, units are percentage points.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-capital-depth-title-en fig-capital-depth-desc-en" viewBox="0 0 440 280" width="100%">
    <title id="fig-capital-depth-title-en">The diminishing-return mechanism of capital deepening</title>
    <desc id="fig-capital-depth-desc-en">The horizontal axis is capital per worker and the vertical axis is output per worker. The slope falls as capital per worker rises, so the same extra unit of capital adds less output when capital is already high. Illustrative curve, no real data.</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="62" y1="220" x2="400" y2="220"></line>
      <line x1="62" y1="220" x2="62" y2="44"></line>
    </g>
    <path d="M 82 180 C 140 120, 210 88, 290 72 C 340 64, 370 62, 392 61" fill="none" stroke="var(--accent)" stroke-width="2.6"></path>
    <line x1="150" y1="114" x2="150" y2="220" stroke="var(--gold)" stroke-width="1" stroke-dasharray="4 4"></line>
    <line x1="300" y1="70" x2="300" y2="220" stroke="var(--gold)" stroke-width="1" stroke-dasharray="4 4"></line>
    <text x="156" y="130" font-size="10" fill="var(--gold)" font-family="inherit">same +1 unit of capital</text>
    <text x="156" y="146" font-size="10" fill="var(--gold)" font-family="inherit">adds more output</text>
    <text x="306" y="88" font-size="10" fill="var(--gold)" font-family="inherit">smaller increment</text>
    <g fill="var(--muted)" font-size="10.5" font-family="inherit">
      <text x="48" y="224">0</text>
      <text x="140" y="238">k1</text>
      <text x="290" y="238">k2</text>
      <text x="336" y="258">capital per worker k</text>
      <text x="8" y="46">output per worker y</text>
    </g>
  </svg>
  <figcaption>Figure 3: the diminishing-return mechanism of capital deepening. Moving from k1 to k2, the same extra unit of capital adds less output; illustrative curve, no real data.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-tfp-boundary-title-en fig-tfp-boundary-desc-en" viewBox="0 0 440 310" width="100%">
    <title id="fig-tfp-boundary-title-en">Boundary conditions for the TFP residual</title>
    <desc id="fig-tfp-boundary-desc-en">The TFP residual contains at least four categories: technological change, organization and allocation, capacity utilization, and measurement error with unobserved inputs. Calling the whole residual “technology” overstates technology and hides institutions and statistics. Illustrative teaching model, not a complete decomposition.</desc>
    <rect x="20" y="42" width="190" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="66" font-size="11" fill="var(--text)" font-family="inherit">technological change</text>
    <text x="34" y="86" font-size="10" fill="var(--muted)" font-family="inherit">new products, processes, software</text>
    <text x="34" y="102" font-size="10" fill="var(--muted)" font-family="inherit">— only one part</text>
    <rect x="230" y="42" width="190" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="244" y="66" font-size="11" fill="var(--text)" font-family="inherit">organization and allocation</text>
    <text x="244" y="86" font-size="10" fill="var(--muted)" font-family="inherit">management, division of labour, factor flows</text>
    <text x="244" y="102" font-size="10" fill="var(--muted)" font-family="inherit">— also enters the residual</text>
    <rect x="20" y="130" width="190" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="154" font-size="11" fill="var(--text)" font-family="inherit">capacity utilization</text>
    <text x="34" y="174" font-size="10" fill="var(--muted)" font-family="inherit">recession idling, recovery restart</text>
    <text x="34" y="190" font-size="10" fill="var(--muted)" font-family="inherit">— short-run swings get misread</text>
    <rect x="230" y="130" width="190" height="70" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="244" y="154" font-size="11" fill="var(--text)" font-family="inherit">measurement error</text>
    <text x="244" y="174" font-size="10" fill="var(--muted)" font-family="inherit">definitions, depreciation, hidden inputs</text>
    <text x="244" y="190" font-size="10" fill="var(--muted)" font-family="inherit">— the residual is not pure technology</text>
    <text x="20" y="236" font-size="10.5" fill="var(--muted)" font-family="inherit">So: TFP up ≠ a technology breakthrough; TFP down ≠ technological retreat.</text>
    <text x="20" y="260" font-size="10.5" fill="var(--muted)" font-family="inherit">Illustrative teaching model: 4 residual sources, not a complete growth decomposition.</text>
  </svg>
  <figcaption>Figure 4: boundary conditions for the TFP residual. Technology, organization, utilization and measurement error all enter it; illustrative four-category model, and TFP is not the same as technological progress.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-037-gfcf-5-en-t wbf-eco-037-gfcf-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-037-gfcf-5-en-t">Gross fixed capital formation (% of GDP, 1990–2024)</title>
<desc id="wbf-eco-037-gfcf-5-en-d">World Bank annual gross fixed capital formation as a share of GDP; complete annual observations for five countries from 1990 to 2024 (35 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,180.7 53.2,167.8 64.4,139.6 75.5,98.3 86.7,114.4 97.9,127.2 109.1,131.6 120.2,135.7 131.4,124.5 142.6,126.9 153.8,127.1 164.9,122.1 176.1,112.6 187.3,93.6 198.5,85.8 209.6,86.3 220.8,90.9 232.0,96.1 243.2,89.2 254.4,60.8 265.5,60.1 276.7,60.1 287.9,57.9 299.1,56.7 310.2,61.0 321.4,71.8 332.6,75.1 343.8,73.1 354.9,67.1 366.1,67.9 377.3,70.4 388.5,73.5 399.6,74.2 410.8,79.0 422.0,83.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,197.0 53.2,204.2 64.4,206.0 75.5,204.4 86.7,202.4 97.9,199.6 109.1,196.8 120.2,195.2 131.4,191.0 142.6,187.8 153.8,185.6 164.9,189.3 176.1,195.4 187.3,194.9 198.5,191.8 209.6,186.9 220.8,186.2 232.0,190.6 243.2,197.3 254.4,212.3 265.5,215.3 276.7,212.7 287.9,207.9 299.1,206.4 310.2,202.3 321.4,200.9 332.6,200.7 343.8,198.8 354.9,196.9 366.1,196.7 377.3,195.2 388.5,197.0 399.6,196.7 410.8,196.5 422.0,196.6"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,167.5 53.2,176.7 64.4,173.6 75.5,182.3 86.7,184.2 97.9,173.3 109.1,177.1 120.2,172.0 131.4,171.3 142.6,158.5 153.8,167.9 164.9,143.8 176.1,153.6 187.3,153.6 198.5,139.0 209.6,126.4 220.8,121.3 232.0,107.6 243.2,114.3 254.4,119.0 265.5,123.5 276.7,116.8 287.9,122.2 299.1,135.4 310.2,142.9 321.4,151.2 332.6,154.5 343.8,154.6 354.9,146.7 366.1,152.9 377.3,159.8 388.5,146.0 399.6,129.2 410.8,132.3 422.0,133.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,102.3 53.2,106.0 64.4,114.9 75.5,122.0 86.7,129.4 97.9,131.1 109.1,124.5 120.2,130.3 131.4,140.9 142.6,143.5 153.8,145.1 164.9,149.6 176.1,158.4 187.3,162.8 198.5,165.7 209.6,162.6 220.8,161.5 232.0,165.2 243.2,165.6 254.4,176.1 265.5,183.0 276.7,178.7 287.9,175.6 299.1,170.9 310.2,165.5 321.4,165.7 332.6,167.2 343.8,165.4 354.9,163.5 366.1,160.7 377.3,161.0 388.5,161.3 399.6,156.7 410.8,156.6 422.0,156.8"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,178.0 53.2,175.1 64.4,174.1 75.5,180.5 86.7,180.1 97.9,183.6 109.1,186.9 120.2,189.1 131.4,188.3 142.6,187.5 153.8,187.2 164.9,195.4 176.1,205.6 187.3,209.5 198.5,212.1 209.6,212.5 220.8,208.2 232.0,206.7 243.2,205.2 254.4,212.1 265.5,209.9 276.7,204.9 287.9,205.2 299.1,207.7 310.2,206.4 321.4,206.8 332.6,205.0 343.8,204.6 354.9,200.5 366.1,198.6 377.3,197.7 388.5,198.7 399.6,195.2 410.8,198.1 422.0,202.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">46.1 % of GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">16.3 % of GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">India</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Japan</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">Germany</text>
</svg>
  <figcaption>Figure 5: Gross fixed capital formation (% of GDP, 1990–2024). Unit: % of GDP; sample: 5 countries, complete annual series from 1990 to 2024, 35 annual observations (China, United States, India, Japan, Germany); Source: World Bank Open Data (NE.GDI.FTOT.ZS), see source [12]; reproducible data table: docs/data-verification/wb-eco-037-gfcf.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-037-gdp-pc-growth-6-en-t wbf-eco-037-gdp-pc-growth-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-037-gdp-pc-growth-6-en-t">GDP per capita growth: five countries (1961–2025)</title>
<desc id="wbf-eco-037-gdp-pc-growth-6-en-d">World Bank annual GDP per capita growth (constant 2015 US$); complete annual observations for five countries from 1961 to 2025 (65 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 47.9,140.1 53.9,88.1 59.8,58.9 65.8,63.6 71.7,88.1 77.6,146.9 83.6,141.0 89.5,65.2 95.4,56.7 101.4,101.0 107.3,111.7 113.3,96.6 119.2,115.7 125.1,91.1 131.1,128.0 137.0,93.7 142.9,79.8 148.9,93.5 154.8,92.3 160.8,102.4 166.7,88.8 172.6,82.3 178.6,65.5 184.5,72.2 190.4,89.2 196.4,79.7 202.3,81.3 208.3,106.7 214.2,107.5 220.1,87.1 226.1,68.4 232.0,69.5 237.9,72.5 243.9,79.9 249.8,83.6 255.8,86.0 261.7,90.8 267.6,91.1 273.6,87.7 279.5,88.4 285.4,84.8 291.4,81.4 297.3,81.1 303.3,76.2 309.2,71.6 315.1,66.0 321.1,82.6 327.0,83.5 332.9,79.0 338.9,83.5 344.8,89.9 350.8,90.2 356.7,91.2 362.6,92.8 368.6,93.5 374.5,93.2 380.4,93.2 386.4,95.3 392.3,108.7 398.3,84.9 404.2,104.8 410.1,95.9 416.1,97.5 422.0,97.3"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,114.2 47.9,99.8 53.9,105.6 59.8,100.3 65.8,97.6 71.7,96.8 77.6,111.3 83.6,102.5 89.5,108.7 95.4,120.0 101.4,109.1 107.3,101.1 113.3,99.2 119.2,121.9 125.1,120.9 131.1,100.1 137.0,103.2 142.9,100.0 148.9,108.9 154.8,121.0 160.8,110.8 166.7,126.7 172.6,103.0 178.6,93.0 184.5,104.4 190.4,107.1 196.4,107.0 202.3,104.4 208.3,106.4 214.2,113.7 220.1,121.8 226.1,108.7 232.0,111.2 237.9,106.2 243.9,111.0 249.8,106.9 255.8,104.6 261.7,104.3 267.6,103.1 273.6,105.6 279.5,116.6 285.4,113.6 291.4,109.3 297.3,105.7 303.3,107.0 309.2,109.8 315.1,112.6 321.1,119.6 327.0,129.2 332.9,109.7 338.9,113.6 344.8,111.0 350.8,111.5 356.7,110.1 362.6,108.6 368.6,112.7 374.5,110.0 380.4,107.7 386.4,108.8 392.3,125.7 398.3,94.2 404.2,109.2 410.1,108.7 416.1,109.7 422.0,110.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,75.3 47.9,87.0 53.9,89.0 59.8,77.3 65.8,99.0 71.7,80.6 77.6,79.5 83.6,73.2 89.5,74.9 95.4,119.3 101.4,107.4 107.3,90.8 113.3,92.2 119.2,125.9 125.1,109.8 131.1,105.8 137.0,103.9 142.9,100.4 148.9,99.4 154.8,109.0 160.8,103.6 166.7,106.8 172.6,106.0 178.6,102.2 184.5,99.4 190.4,106.1 196.4,100.7 202.3,92.9 208.3,99.9 214.2,99.5 220.1,105.3 226.1,114.7 232.0,119.6 237.9,113.8 243.9,108.7 249.8,105.9 255.8,112.3 261.7,124.1 267.6,118.5 273.6,106.0 279.5,116.3 285.4,117.0 291.4,112.1 297.3,108.7 303.3,109.6 309.2,111.0 315.1,110.5 321.1,121.0 327.0,138.6 332.9,101.1 338.9,116.5 344.8,109.7 350.8,108.5 356.7,112.6 362.6,109.4 368.6,113.7 374.5,110.1 380.4,112.9 386.4,117.1 392.3,131.4 398.3,101.4 404.2,109.8 410.1,112.0 416.1,115.8 422.0,110.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,103.4 47.9,102.7 53.9,109.8 59.8,94.9 65.8,100.3 71.7,109.2 77.6,119.4 83.6,97.1 89.5,92.0 95.4,98.8 101.4,105.5 107.3,102.3 113.3,99.9 119.2,113.3 125.1,118.3 131.1,96.4 137.0,103.1 142.9,104.9 148.9,101.2 154.8,112.0 160.8,115.1 166.7,117.6 172.6,109.6 178.6,104.6 184.5,107.0 190.4,108.1 196.4,111.8 202.3,104.2 208.3,104.9 214.2,100.3 220.1,100.3 226.1,111.9 232.0,122.6 237.9,108.1 243.9,111.9 249.8,113.7 255.8,110.1 261.7,108.7 267.6,108.8 273.6,106.3 279.5,111.0 285.4,118.0 291.4,118.7 297.3,112.0 303.3,113.0 309.2,101.7 315.1,105.2 321.1,112.4 327.0,136.3 332.9,100.5 338.9,95.2 344.8,115.3 350.8,115.8 356.7,109.7 362.6,113.1 368.6,111.0 374.5,107.1 380.4,113.0 386.4,113.3 392.3,131.8 398.3,101.9 404.2,109.4 410.1,120.7 416.1,117.5 422.0,115.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,111.8 47.9,114.6 53.9,103.3 59.8,98.0 65.8,134.4 71.7,124.6 77.6,95.9 83.6,112.0 89.5,100.4 95.4,105.9 101.4,118.7 107.3,126.6 113.3,112.8 119.2,120.6 125.1,91.9 131.1,119.1 137.0,98.8 142.9,104.2 148.9,144.1 154.8,100.8 160.8,103.3 166.7,112.4 172.6,98.6 178.6,111.2 184.5,105.9 190.4,107.6 196.4,110.4 202.3,89.7 208.3,103.0 214.2,104.5 220.1,120.6 226.1,104.3 232.0,106.9 237.9,99.7 243.9,96.3 249.8,96.3 255.8,108.9 261.7,101.0 267.6,91.2 273.6,109.4 279.5,105.7 285.4,109.3 291.4,94.1 297.3,93.8 303.3,93.5 309.2,92.7 315.1,93.9 321.1,110.5 327.0,93.0 332.9,90.7 338.9,102.5 344.8,101.5 350.8,97.9 356.7,93.9 362.6,91.5 368.6,90.5 374.5,95.8 380.4,96.8 386.4,106.1 392.3,141.4 398.3,83.7 404.2,90.4 410.1,92.7 416.1,93.2 422.0,90.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">19.5 % per year</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-29.9 % per year</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1961</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: GDP per capita growth: five countries (1961–2025). Unit: % per year; sample: 5 countries, complete annual series from 1961 to 2025, 65 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (NY.GDP.PCAP.KD.ZG), see source [3]; reproducible data table: docs/data-verification/wb-eco-037-gdp-pc-growth.csv.</figcaption>
</figure>

## Common mistakes

**“TFP is technological progress.”** TFP is a residual that includes technology, organization, allocation, utilization and measurement error [1]. Treating it as pure technology overstates technology and understates institutions.

**“A large capital contribution means investment-driven success.”** If capital is used at low marginal return, a large contribution may reflect low-return input accumulation; TFP and returns still matter.

**“Growth accounting proves causation.”** It is a decomposition, not identification; inputs and TFP may both respond to a third factor [2].

**“Growth per worker comes only from capital deepening.”** Per-worker growth equals the capital-deepening contribution plus TFP; long-run sustained growth depends mainly on TFP, while capital deepening can matter a lot in the short run.

### Decision sheet: Growth accounting formula, Capital deepening and human capital and TFP residual on one table

This sheet does not repeat the definition of “Growth Accounting: Capital Deepening, Human Capital and TFP”. It puts “Growth accounting formula”, “Capital deepening and human capital” and “TFP residual” on one table. This is a method article: write the inputs, steps and failure conditions in full. Start with a testable question: within one observable quarter to a year, which change in Growth accounting formula would move TFP residual? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of Growth accounting formula first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between Growth accounting formula and Capital deepening and human capital? ““TFP is technological progress.”” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from Capital deepening and human capital to TFP residual. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-037: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-037: Write the refutation. If Growth accounting formula rises and TFP residual does not move as expected, Capital deepening and human capital may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-037: Bring the institution back. Growth accounting formula is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-037: If only one line can survive, keep the threshold for TFP residual: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-037: This sheet is not a one-off exercise. Whenever a new number appears, return to the Growth accounting formula or TFP residual cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-037: When archiving the sheet for “Growth Accounting: Capital Deepening, Human Capital and TFP”, write the Growth accounting formula and TFP residual headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-037: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Related

- **ECO-017 Growth and Productivity** covers growth sources and institutions; this article provides a calculable decomposition.
- **ECO-011 Macroeconomic Equilibrium** connects capital and labour shares, output gaps and the accounting result.
- **RES-013 Regression and Econometrics** explains why the residual is not a causal estimate; identifying TFP changes needs panels, instruments or natural experiments.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Output grows 4%, capital 5%, labour 2%, and capital's share is 0.35. Calculate the capital, labour and TFP contributions.
2. Country A's capital per worker grows 3%, capital's share is 0.4, and output per worker grows 2%. Calculate the capital-deepening and TFP contributions.
3. In a recession TFP falls from 1.5% to -0.5%, while capital and labour input also fall. Explain why this is not proof of “technological retreat”.
4. In 100 words, state the core metric in "Growth Accounting: Capital Deepening, Human Capital and TFP", including its denominator and unit.
5. Write "Growth accounting formula" and "Capital deepening and human capital" as observable variables and name the time gap between them.
6. Find one rule change in "TFP residual" and explain how it changes sample coverage.
7. In "Growth Accounting: Capital Deepening, Human Capital and TFP": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Growth Accounting: Capital Deepening, Human Capital and TFP": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Growth Accounting: Capital Deepening, Human Capital and TFP": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Source check.** Return to source [1], Productivity and Costs: Multifactor Productivity, and locate one checkable fact about "Growth accounting formula" used in "Growth Accounting: Capital Deepening, Human Capital and TFP". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
11. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Growth accounting formula".
12. **Source check (advanced).** In "Growth Accounting: Capital Deepening, Human Capital and TFP", which claim does registered core source [1] ("Productivity and Costs: Multifactor Productivity") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: ECO-017 Growth and Productivity covers growth sources and institutions; this article provides a calculable decomposition. Using the core concepts of "Growth Accounting: Capital Deepening, Human Capital and TFP", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is U.S. Bureau of Labor Statistics, "Productivity and Costs: Multifactor Productivity" (https://www.bls.gov/news.release/prod3.nr0.htm, accessed 2026-11-23), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: ECO-017 Growth and Productivity covers growth sources and institutions; this article provides a calculable decomposition. In light of the article's core idea: Growth accounting decomposes output growth into the contributions of measured inputs and a residual.  Also state the boundary or counterexample: Factor shares must reflect costs.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-037-01"></div>

<div data-photo="PH-ECO-037-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Bureau of Labor Statistics | Used to check the definition of multifactor productivity, its contribution conventions and residual nature; BLS coverage is the business sector, and the text does not equate it with the whole economy. |
| [2] OpenStax | Used to check the contributions of capital deepening, human capital, technological change and institutions to growth; the text uses them as accounting categories, not a single cause. |
| [3] World Bank, World Development Indicators | Used to check the public definition of GDP per capita growth; the text uses no real country values and only explains how per-worker growth can be compared with capital deepening and TFP. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Human capital index plus (HCI+): health pillar score, female (scale 0–50)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Human capital index plus (HCI+): health pillar score, male (scale 0–50)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Human capital index plus (HCI+): health pillar score, total (scale 0–50)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Human capital index plus (HCI+): on-the-job learning pillar score, female (scale -30–87)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Employers (%), Male” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show long-run differences in capital-formation intensity; the investment share is a flow measure and does not directly measure allocation efficiency. |

## Sources

1. U.S. Bureau of Labor Statistics, *Productivity and Costs: Multifactor Productivity*. https://www.bls.gov/news.release/prod3.nr0.htm
2. OpenStax, *Principles of Economics 3e*, 20.3 Components of Economic Growth. https://openstax.org/books/principles-economics-3e/pages/20-3-components-of-economic-growth
3. World Bank, *GDP per capita growth (annual %)*, World Development Indicators. https://data.worldbank.org/indicator/NY.GDP.PCAP.KD.ZG
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
7. World Bank. *Human capital index plus (HCI+): health pillar score, female (scale 0–50) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/HD_HCIP_HLTH_FE> (accessed 2026-12-19)
8. World Bank. *Human capital index plus (HCI+): health pillar score, male (scale 0–50) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/HD_HCIP_HLTH_MA> (accessed 2026-12-19)
9. World Bank. *Human capital index plus (HCI+): health pillar score, total (scale 0–50) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/HD_HCIP_HLTH_TO> (accessed 2026-12-19)
10. World Bank. *Human capital index plus (HCI+): on-the-job learning pillar score, female (scale -30–87) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/HD_HCIP_OTJL_FE> (accessed 2026-12-19)
11. World Bank. *Employers (%), Male — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.1.Employer.All> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator NE.GDI.FTOT.ZS: Gross fixed capital formation (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/NE.GDI.FTOT.ZS> (accessed 2026-12-21)
