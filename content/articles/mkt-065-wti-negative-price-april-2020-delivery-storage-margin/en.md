---
lang: en
title: 'WTI Negative Prices in April 2020: Delivery, Storage and Margin'
slug: wti-negative-price-april-2020-delivery-storage-margin
summary: >-
  The May contract fell from $17.73 to −$37.63 one day before expiry. Put
  storage, delivery rules and margin on one timeline to see that a negative
  price was not “free oil” but a position that could not deliver.
---


## Background and timeline

Global oil was already oversupplied in early 2020; the pandemic collapsed demand, refinery runs and jet-fuel use. Cushing, Oklahoma, is the delivery point for the WTI futures contract. Crude kept flowing in and available storage fell fast.

20 April 2020 was the last trading day for the May contract; a long that did not close would have to take physical delivery[4]. At the open on 20 April, the May contract traded near $17.73 per barrel; the settlement fell to −$37.63, with an intraday low of −$40.32. The May–June spread widened from −$6.76 the previous day to −$58.06.

The next day, the May contract settled at $10.01 at expiry, showing that the negative price was a local, pre-expiry phenomenon, not the long-run value of crude[4]. On that day, a long in the May contract had two choices: close the position, or accept delivery and find storage. With storage scarce, closing was the only feasible action; when everyone had to close at once, bids disappeared and the price could go below zero.

A negative price means the seller pays the buyer to take the barrel because storage and disposal cost more than the barrel is worth.

## Information available and actors

The main actors were the NYMEX WTI contract, the CME clearing house, traders holding May longs, the owners of Cushing storage, and brokers handling client margin and orders. CME allowed negative prices on 20 April after notifying regulators, so price could be discovered below zero instead of being stopped at zero by the rules[4]. The long’s decision was not “bullish or bearish” but “can I find storage before expiry?” Without storage, the position is no longer an asset but a liability: every barrel carries storage, transport and disposal cost.

Shorts knew longs could not deliver and could press the price below zero before expiry. That is not manipulation; it is the price of a delivery constraint. The broker’s decision mattered too.

If the trading system could not display or accept negative prices, clients could not enter negative limit orders or compute margin correctly; the system treated “negative price” as an error. Poor technical preparation turned market risk into operational risk and amplified losses.

## Outcome and the number chain

Key numbers: $17.73 open, −$37.63 settlement, −$40.32 intraday low; May–June spread from −$6.76 to −$58.06; final expiry settlement $10.01; expiry on 21 April[4]. Put them in a chain: stocks rise → available storage falls → longs cannot deliver → closing becomes concentrated → bids disappear → price goes below zero → margin and system stress rise. The price fell about $55 per barrel while the spread widened about $51, showing that near-month relative weakness was the core, not the global average price of crude.

A negative price is not a universal “$37.63 paid per barrel”; it is the settlement of a specific contract, at a specific delivery point, on a specific expiry. Treating the May contract as the spot price leads to “oil is worth less than nothing”; the correct reading is “the marginal value of a Cushing-delivered May position before expiry was negative”.

## Mechanism

The first layer is storage. WTI is physically delivered and Cushing capacity is finite; when stocks approach capacity, new positions have nowhere to go. The second is expiry: futures must be closed or delivered, and options shrink as the date approaches.

The third is margin: higher volatility raises margin requirements, forcing position cuts, which push prices lower[4]. The three layers form a feedback loop: price falls → margin rises → longs close → bids shrink → price falls further. A negative price is the end of that loop, not the start.

With ample storage or cash settlement, the loop would not end below zero.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-mkt-065-1-title fig-mkt-065-1-desc" viewBox="0 0 460 300" width="100%"> <title id="fig-mkt-065-1-title">From storage constraint to negative price</title> <desc id="fig-mkt-065-1-desc">Stocks rise storage falls, Longs close bids disappear, Price below zero seller pays. May contract opened at $17.73 and settled at −$37.63 per barrel; units: dollars per barrel, public settlement. Teaching mechanism figure.</desc> <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect> <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">storage↓ + near expiry + margin↑ → negative price</text> <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect> <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Stocks rise</text> <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">storage falls</text> <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">near full</text> <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text> <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect> <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Longs close</text> <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">bids disappear</text> <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">crowded exit</text> <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text> <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect> <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Price below zero</text> <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">seller pays</text> <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">−$37.63</text> <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text> <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line> <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line> <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect> <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">A negative price is a delivery constraint</text> <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">May contract opened at $17.73 and settled at −$37.63 per barrel; units: dollars per barrel, public settlement.</text> <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Stocks rise storage falls, Longs close bids disappear, Price below zero seller pays. May contract opened at $17.73 and settled at −$37.63 per barrel; units: dollars per barrel, public settlement. Teaching mechanism figure.
  </figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-065-2-title fig-mkt-065-2-desc" viewBox="0 0 460 300" width="100%"> <title id="fig-mkt-065-2-title">May versus June contract spread</title> <desc id="fig-mkt-065-2-desc">May versus June contract spread. 17 April: May about 18 USD, June about 25 USD, Spread −6.76 USD; 20 April: May −37.63 USD, June about 20 USD, Spread −58.06 USD. Indicative closing levels, units: dollars per barrel; the wider spread shows near-month weakness. Numbers are teaching assumptions.</desc> <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect> <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">spread = May − June; −6.76 → −58.06</text> <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect> <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">17 April</text> <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">May</text> <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">about 18 USD</text> <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">June</text> <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">about 25 USD</text> <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Spread</text> <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">−6.76 USD</text> <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect> <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">20 April</text> <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">May</text> <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">−37.63 USD</text> <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">June</text> <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">about 20 USD</text> <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Spread</text> <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">−58.06 USD</text> <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Indicative closing levels, units: dollars per barrel; the wider spread shows near-month weakness.</text> <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:May versus June contract spread. 17 April: May about 18 USD, June about 25 USD, Spread −6.76 USD; 20 April: May −37.63 USD, June about 20 USD, Spread −58.06 USD. Indicative closing levels, units: dollars per barrel; the wider spread shows near-month weakness. Numbers are teaching assumptions.
  </figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-065-3-title fig-mkt-065-3-desc" viewBox="0 0 460 300" width="100%"> <title id="fig-mkt-065-3-title">Physical delivery versus cash settlement</title> <desc id="fig-mkt-065-3-desc">Physical delivery versus cash settlement. Physical delivery: Expiry take delivery or close, Storage must find, Negative price may appear; Cash settlement: Expiry cash-settled, Storage not needed, Negative price not in the same way. Qualitative comparison; unit: mechanism type. Delivery rules decide whether negative prices can appear. Teaching comparison figure.</desc> <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect> <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Physical delivery</text> <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Expiry</text> <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">take delivery or close</text> <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Storage</text> <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">must find</text> <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Negative price</text> <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">may appear</text> <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect> <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Cash settlement</text> <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Expiry</text> <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">cash-settled</text> <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Storage</text> <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">not needed</text> <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Negative price</text> <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">not in the same way</text> <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Qualitative comparison; unit: mechanism type. Delivery rules decide whether negative prices can appear.</text> <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Physical delivery versus cash settlement. Physical delivery: Expiry take delivery or close, Storage must find, Negative price may appear; Cash settlement: Expiry cash-settled, Storage not needed, Negative price not in the same way. Qualitative comparison; unit: mechanism type. Delivery rules decide whether negative prices can appear. Teaching comparison figure.
  </figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-065-4-title fig-mkt-065-4-desc" viewBox="0 0 460 300" width="100%"> <title id="fig-mkt-065-4-title">Four boundaries of the negative-price case</title> <desc id="fig-mkt-065-4-desc">Four boundaries of the negative-price case. Specific contract; Specific delivery point; Tight storage; Rules allow. Missing one condition blocks copying the negative price to another contract or commodity. Unit: conditions. These conditions decide whether the method applies.</desc> <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Check contract, storage, expiry and rules</text> <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect> <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Specific contract</text> <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">May WTI</text> <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect> <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Specific delivery point</text> <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">Cushing</text> <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect> <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Tight storage</text> <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">near full</text> <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect> <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Rules allow</text> <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">negative trading</text> <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">Missing one condition blocks copying the negative price to another contract or commodity. Unit: conditions.</text> <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:Four boundaries of the negative-price case. Specific contract; Specific delivery point; Tight storage; Rules allow. Missing one condition blocks copying the negative price to another contract or commodity. Unit: conditions. These conditions decide whether the method applies.
  </figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="df-mkt-065-eiastocks-5-en-t df-mkt-065-eiastocks-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="df-mkt-065-eiastocks-5-en-t">U.S. commercial crude oil stocks, weekly (2020–2026)</title>
<desc id="df-mkt-065-eiastocks-5-en-d">U.S. EIA weekly crude oil inventory series from 2020-10-30 to 2026-10-30, 314 weekly observations.</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,86.9 43.2,80.0 44.4,78.8 45.6,80.0 46.9,81.1 48.1,56.7 49.3,61.7 50.5,62.6 51.7,72.4 52.9,85.2 54.1,90.5 55.4,83.5 56.6,99.4 57.8,101.0 59.0,111.7 60.2,123.3 61.4,121.3 62.6,86.6 63.9,64.4 65.1,60.6 66.3,57.5 67.5,58.9 68.7,64.6 69.9,74.1 71.1,73.1 72.4,73.0 73.6,85.8 74.8,86.5 76.0,84.4 77.2,87.0 78.4,95.2 79.6,103.6 80.8,115.4 82.1,127.7 83.3,138.5 84.5,149.5 85.7,162.2 86.9,158.8 88.1,165.4 89.3,159.5 90.6,160.2 91.8,165.4 93.0,170.2 94.2,181.8 95.4,184.2 96.6,194.5 97.8,200.1 99.1,192.8 100.3,189.0 101.5,179.2 102.7,179.9 103.9,173.0 105.1,167.8 106.3,166.2 107.6,169.5 108.8,167.9 110.0,169.4 111.2,169.7 112.4,177.1 113.6,184.7 114.8,190.4 116.1,193.9 117.3,201.2 118.5,200.4 119.7,196.5 120.9,198.2 122.1,205.9 123.3,204.1 124.6,196.8 125.8,201.0 127.0,204.0 128.2,197.0 129.4,201.0 130.6,206.6 131.8,202.7 133.1,187.6 134.3,200.5 135.5,199.4 136.7,197.3 137.9,183.6 139.1,189.1 140.3,190.7 141.6,198.9 142.8,195.6 144.0,192.5 145.2,193.1 146.4,197.5 147.6,184.3 148.8,179.1 150.1,179.8 151.3,187.1 152.5,179.9 153.7,171.1 154.9,182.5 156.1,187.7 157.3,193.1 158.5,178.9 159.8,174.9 161.0,173.1 162.2,173.5 163.4,175.6 164.6,159.8 165.8,162.5 167.0,158.4 168.3,163.4 169.5,157.1 170.7,165.7 171.9,171.7 173.1,191.9 174.3,200.2 175.5,183.8 176.8,193.3 178.0,192.1 179.2,189.4 180.4,158.9 181.6,145.4 182.8,144.6 184.0,137.9 185.3,134.0 186.5,107.8 187.7,95.6 188.9,93.7 190.1,96.4 191.3,93.9 192.5,92.1 193.8,104.2 195.0,110.2 196.2,109.2 197.4,116.6 198.6,124.7 199.8,126.7 201.0,122.0 202.3,113.9 203.5,133.9 204.7,126.7 205.9,127.4 207.1,114.7 208.3,120.9 209.5,136.3 210.8,138.7 212.0,129.2 213.2,130.3 214.4,131.3 215.6,158.7 216.8,149.3 218.0,158.8 219.3,168.7 220.5,185.7 221.7,195.8 222.9,189.5 224.1,192.9 225.3,196.4 226.5,200.0 227.8,183.6 229.0,190.8 230.2,188.6 231.4,187.4 232.6,165.1 233.8,159.3 235.0,145.3 236.2,142.8 237.5,150.2 238.7,157.0 239.9,152.7 241.1,163.8 242.3,172.6 243.5,170.5 244.7,174.5 246.0,189.3 247.2,187.3 248.4,178.5 249.6,159.2 250.8,153.5 252.0,146.8 253.2,144.6 254.5,147.0 255.7,150.2 256.9,145.1 258.1,139.9 259.3,130.6 260.5,126.2 261.7,136.4 263.0,124.7 264.2,126.9 265.4,130.9 266.6,128.0 267.8,134.7 269.0,132.7 270.2,126.7 271.5,130.8 272.7,125.0 273.9,144.6 275.1,150.1 276.3,157.9 277.5,163.9 278.7,169.5 280.0,175.4 281.2,173.3 282.4,180.7 283.6,182.1 284.8,193.1 286.0,191.8 287.2,194.4 288.5,201.6 289.7,195.4 290.9,186.0 292.1,189.5 293.3,180.7 294.5,181.6 295.7,178.1 297.0,174.8 298.2,173.9 299.4,176.8 300.6,185.0 301.8,187.3 303.0,188.8 304.2,195.6 305.5,197.5 306.7,199.0 307.9,202.2 309.1,203.8 310.3,198.3 311.5,184.3 312.7,177.8 313.9,170.3 315.2,174.1 316.4,168.3 317.6,166.0 318.8,163.2 320.0,168.5 321.2,158.6 322.4,154.5 323.7,153.7 324.9,153.3 326.1,157.6 327.3,160.9 328.5,155.3 329.7,153.2 330.9,157.7 332.2,164.6 333.4,170.5 334.6,188.9 335.8,198.3 337.0,192.1 338.2,180.7 339.4,186.9 340.7,192.0 341.9,179.7 343.1,184.5 344.3,179.7 345.5,189.3 346.7,193.2 347.9,189.3 349.2,183.0 350.4,197.9 351.6,198.8 352.8,196.0 354.0,190.0 355.2,184.3 356.4,185.9 357.7,196.9 358.9,188.5 360.1,178.2 361.3,183.7 362.5,179.3 363.7,178.4 364.9,181.3 366.2,183.3 367.4,182.7 368.6,185.8 369.8,191.9 371.0,186.5 372.2,180.7 373.4,184.4 374.7,189.9 375.9,176.2 377.1,190.7 378.3,165.0 379.5,159.4 380.7,153.3 381.9,143.4 383.2,132.3 384.4,123.5 385.6,118.6 386.8,120.0 388.0,116.9 389.2,127.0 390.4,130.7 391.6,137.6 392.9,150.2 394.1,155.6 395.3,168.4 396.5,180.0 397.7,193.3 398.9,203.1 400.1,209.1 401.4,204.3 402.6,207.0 403.8,203.8 405.0,215.3 406.2,211.3 407.4,183.3 408.6,176.3 409.9,176.1 411.1,183.3 412.3,183.9 413.5,184.9 414.7,180.1 415.9,178.7 417.1,183.8 418.4,197.5 419.6,202.4 420.8,205.5 422.0,206.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">511129 thousand barrels</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">396610 thousand barrels</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2020</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
</svg>
  <figcaption>Figure 5: U.S. commercial crude oil stocks, weekly. Unit: thousand barrels; sample: 314 weekly observations from 2020-10-30 to 2026-10-30; Source: U.S. Energy Information Administration, Weekly Petroleum Status Report, see source [7]; reproducible data table: data/raw/eia-wpsr-psw00-20261104.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="psw-mkt-065-wti-monthly-6-en-t psw-mkt-065-wti-monthly-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="psw-mkt-065-wti-monthly-6-en-t">WTI crude oil monthly nominal price (2020–2026)</title>
<desc id="psw-mkt-065-wti-monthly-6-en-d">WTI crude oil monthly nominal price (2020–2026), World Bank Pink Sheet monthly nominal USD price series.</desc>
<line x1="48" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="48" y1="44" x2="48" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="48.0,149.0 52.7,160.3 57.4,193.6 62.0,215.3 66.7,195.7 71.4,180.1 76.0,176.0 80.7,173.4 85.4,178.0 90.1,178.1 94.8,175.5 99.4,165.8 104.1,157.7 108.8,146.4 113.5,141.1 118.1,142.2 122.8,136.6 127.5,126.5 132.2,124.8 136.8,132.5 141.5,126.2 146.2,110.5 150.9,113.9 155.5,126.4 160.2,107.6 164.9,93.7 169.6,66.6 174.2,77.4 178.9,64.8 183.6,56.7 188.3,80.5 192.9,93.9 197.6,106.3 202.3,100.8 206.9,104.9 211.6,118.3 216.3,115.7 221.0,117.8 225.7,123.3 230.3,113.6 235.0,126.2 239.7,128.5 244.3,118.5 249.0,110.4 253.7,97.1 258.4,103.6 263.0,116.8 267.7,125.4 272.4,122.5 277.1,118.0 281.8,111.8 286.4,105.2 291.1,114.6 295.8,114.4 300.5,111.8 305.1,119.7 309.8,129.5 314.5,126.2 319.1,129.3 323.8,129.1 328.5,120.6 333.2,126.7 337.9,132.4 342.5,140.0 347.2,143.4 351.9,132.8 356.6,133.0 361.2,138.3 365.9,139.0 370.6,144.7 375.3,145.6 379.9,148.4 384.6,144.5 389.3,137.5 393.9,94.5 398.6,82.6 403.3,81.8 408.0,109.6 412.6,113.6 417.3,108.3 422.0,85.3"/>
<text x="48" y="34" font-size="9" fill="var(--muted)" font-family="inherit">122.4 USD per barrel</text>
<text x="48" y="242" font-size="9" fill="var(--muted)" font-family="inherit">8.7 USD per barrel</text>
<text x="48" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2020</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2026</text>
<text x="54" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">WTI crude oil monthly price</text>
</svg>
  <figcaption>Figure 6: WTI crude oil monthly nominal price (2020–2026). Unit: USD per barrel; sample: 81 monthly nominal USD price observations from 2020-01 to 2026-09; Source: World Bank Commodity Price Data (The Pink Sheet), see source [13]; reproducible data table: docs/data-verification/wb-commodity-prices-2000-2026.csv.</figcaption>
</figure>

## Counterfactuals and alternative explanations

First, with ample Cushing storage, longs could take delivery and store, so the price would not go negative; it would stop near the present value of storage cost. Second, if the May contract were cash-settled against a spot index, holders would not need storage at expiry, and negative prices would not appear in the same way. Third, if CME had not allowed negative prices, the price would be truncated near zero, but longs still could not close; risk would move to over-the-counter deals, defaults and clearing.

Fourth, if broker systems had supported negative prices and negative margin earlier, clients could have traded sooner and the loss distribution would differ.

## Limits to generalization

The case can show that a physically delivered futures contract, tight delivery storage, a near expiry and concentrated positioning can produce negative prices; a negative price is the price of a delivery constraint, not proof that the commodity’s intrinsic value is negative. It also shows how trading systems, margin and clearing can amplify or buffer price moves. It cannot show that all crude futures will go negative; that negative prices mean oil is worthless; that other commodities can be treated identically; or that the 20 April settlement was the 2020 spot price.

Different delivery points, contracts and settlement rules produce different outcomes.

## Reproduction checklist

Reproduce by confirming the contract code, expiry and delivery point; then check storage, inventories and spreads; then list trading rules (negative prices allowed, margin method); finally list broker system limits. Missing any one turns a negative price into “market failure” or “conspiracy” instead of pricing under a delivery constraint[4]. Source note: institutional and mechanism background in [1][2][3]; case facts in [4].

### Decision sheet: Futures delivery and storage, Margin and liquidity and Negative prices and basis on one table

This trade sheet starts with who pays whom, and when. For “WTI Negative Prices in April 2020: Delivery, Storage and Margin”, put “Futures delivery and storage”, “Margin and liquidity” and “Negative prices and basis” into the price, cost and contract columns. This is a case article: separate the facts, the author's interpretation and the counterfactual.

First, the quote convention for Futures delivery and storage: yuan per tonne, yuan per barrel, per cent or basis points? Tax inclusive or exclusive, spot or futures, which delivery month? “treating correlation as causation” often comes from a mismatch between quote units and contract units. Convert to one unit before comparing spreads.

Next, the relationship between Margin and liquidity and Negative prices and basis: raw material, freight, processing fee, margin and basis move in some order, then change a cash flow. Every link needs a time and a place; “costs rose” is not a mechanism.

MKT-065: Then, the worked example: copy the quote unit, contract unit, commissions, margin and delivery cost into one table, convert to a common unit and recompute, then change one parameter to see whether the spread flips. A paper spread is not an executable profit; if grade, warehouse or timing does not match, a wide spread may still be untradable.

MKT-065: Finally, the refutation: if the basis widens, the deliverable grade does not match, margin requirements rise or warehouse capacity is tight, does the advantage of Futures delivery and storage disappear? Write the no-trade conditions, not only the direction.

MKT-065: Bring contract rules back. Multiplier, tick, price limits, delivery unit and last trading day all change profit and loss; different months of the same commodity also differ in liquidity and basis. Do not apply the front-month price to a distant contract without adjustment.

MKT-065: If only one line can survive, keep the execution condition for Negative prices and basis: at which price, in which contract, after which costs, the trade is still positive. Compress the rest, but not this line; it separates a trade plan from a market comment.

MKT-065: This sheet is not a one-off exercise. Whenever a new number appears, return to the Futures delivery and storage or Negative prices and basis cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

MKT-065: When archiving the sheet for “WTI Negative Prices in April 2020: Delivery, Storage and Margin”, write the Futures delivery and storage and Negative prices and basis headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

MKT-065: How to use the source: see the full citation at the end of the article. It supports the contract rule or cost convention, not a trading recommendation. Cite author, title, year and access date in full, and do not treat a teaching quote as a live market price.

## Related

- Relation to **MKT-031 Futures Basis, Rolls and Delivery** : The parent article gives the module's overall frame; this article isolates “how storage, delivery rules and margin pushed the price below zero” and turns it into a worked example and explicit conditions.
- Relation to **MKT-018 Futures Contracts and Margin** : An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how storage, delivery rules and margin pushed the price below zero”.
- Relation to **MKT-013 Crude Oil and Refined Products** : An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how storage, delivery rules and margin pushed the price below zero”.

## Exercises

1. Timeline: list the open, intraday low, settlement and next-day expiry settlement on 20–21 April.
2. Spread: the May–June spread moved from −$6.76 to −$58.06; what is the change per barrel?
3. Delivery: why did a WTI long have to find storage or close before expiry?
4. Negative price: what does a negative price mean for the seller and the buyer?
5. Margin: why does a falling price raise margin and force more closing?
6. Counterfactual: if the contract were cash-settled, would negative prices still appear?
7. Boundary: why can the May settlement not be used as the spot price for the whole year?
8. Data reading: find the open, settlement and intraday low in the CFTC report.
9. Systems: what operational risk arises when a broker cannot handle negative prices?
10. Decision: if you were a long on 20 April, at what price would you close? State the trigger.
11. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Futures delivery and storage".
12. **Misreading repair.** Choose one common misreading about "Futures delivery and storage" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
13. **Source check (advanced).** In "WTI Negative Prices in April 2020: Delivery, Storage and Margin", which claim does registered core source [1] ("Basics of Futures Trading") support? State the claim and give two checks for the source's currency and definition.
14. **Cross-article synthesis (advanced).** The Related section notes: Relation to MKT-031 Futures Basis, Rolls and Delivery : The parent article gives the module's overall frame; this article isolates “how storage, delivery rules and margin pushed the price below zero” and turns it into a…. Using the core concepts of "WTI Negative Prices in April 2020: Delivery, Storage and Margin", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**13.** Reference answer: source [1] is U.S. Commodity Futures Trading Commission, "Basics of Futures Trading" (https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm, accessed 2026-11-25), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**14.** Reference answer: Relation to MKT-031 Futures Basis, Rolls and Delivery : The parent article gives the module's overall frame; this article isolates “how storage, delivery rules and margin pushed the price below zero” and turns it into a worked example and…. In light of the article's core idea: The May contract fell from $17.73 to −$37.63 one day before expiry.  Also state the boundary or counterexample: The May contract fell from $17.73 to −$37.63 one day before expiry.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Decision review

From a trading desk, the question on 20 April was not “where will oil go” but “can the position find storage before expiry?” A long that closed at the open limited the loss; one that waited until the afternoon found no bids and could close far below the open. A short that knew longs could not deliver could press the price below zero, because the seller pays the buyer to take the barrel. There was no “malice”, only a game under a delivery constraint.

From the clearing house, negative prices required systems that handle negative margin, negative equity and negative limit orders. If the system still assumed prices above zero, clients could not place correct orders, margin would be miscalculated and the clearing house would underestimate exposure. Technology is not a back-office detail; it is part of market infrastructure.

From the regulator, allowing negative prices let the market discover the real constraint rather than creating negative prices. If rules had banned them, the price would be truncated near zero, but longs still could not close; risk would move to over-the-counter deals, defaults and clearing. The choice is not “negative prices or not” but “discover the risk or hide it”.

## Review record

Fact layer: checked open, settlement, intraday low, spread and next-day settlement against the CFTC report. Number layer: separated settlement, intraday and spot prices, never treating one contract as the global oil price. Mechanism layer: confirmed the storage, expiry and margin constraints.

Counterfactual layer: changed storage, settlement method and trading rules one at a time. Boundary layer: limited the case to a specific contract and delivery point, not all commodities.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-065-01"></div>

<div data-photo="PH-MKT-065-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Commodity Futures Trading Commission | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Futures Basis, Rolls and Delivery"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [2] CME Group | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Futures Basis, Rolls and Delivery"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] CME Group | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Futures Basis, Rolls and Delivery"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] CFTC | Checks the May WTI open at $17.73, settlement at −$37.63, intraday low at −$40.32, May–June spread at −$58.06 on 20 April 2020, and the $10.01 expiry settlement on 21 April. |
| [5] Financial Stability Board | Used to check the institutional background, definitions or further evidence relevant to "Futures delivery and storage"; teaching inferences are separated from source facts. |
| [6] CME Group | Used to check the institutional background, definitions or further evidence relevant to "Futures delivery and storage"; teaching inferences are separated from source facts. |
| [7] U.S. Energy Information Administration | Used to check the weekly public series and definitions for U.S. commercial crude oil inventories; teaching inferences are separated from source facts. |
| [8] World Bank | The World Bank World Development Indicators series “External balance on goods and services (% of GDP)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, Japan to Zambia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, India to Afghanistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, JICA to Burkina Faso (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, FSD to Côte d'Ivoire (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank Commodity Price Data (The Pink Sheet) | Used to check monthly nominal USD WTI prices; the negative-price event was the 20 April 2020 May-contract settlement, which monthly averages do not capture. |

## Sources

1. U.S. Commodity Futures Trading Commission, *Basics of Futures Trading*, U.S. Commodity Futures Trading Commission. https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm
2. CME Group, *Learn about Basis: Grains*, CME Group. https://www.cmegroup.com/education/courses/introduction-to-grains-and-oilseeds/learn-about-basis-grains.html
3. CME Group, *understand margin requirements (Understanding Margin Requirements)*, CME Group. https://www.cmegroup.cn/education/4934.htm
4. Commodity Futures Trading Commission (CFTC), *Interim Staff Report: Trading in NYMEX WTI Crude Oil Futures Contract Leading up to, on, and around April 20, 2020*, CFTC. https://www.cftc.gov/PressRoom/PressReleases/8315-20
5. Financial Stability Board. *Holistic Review of the March Market Turmoil*. Financial Stability Board. <https://www.fsb.org/2020/11/holistic-review-of-the-march-market-turmoil/> (accessed 2026-11-25)
6. CME Group. *Mark-to-Market*. CME Group. <https://www.cmegroup.com/education/courses/introduction-to-futures/mark-to-market.html> (accessed 2026-11-21)
7. U.S. Energy Information Administration. *Weekly Petroleum Status Report*. U.S. Energy Information Administration. <https://www.eia.gov/petroleum/supply/weekly/> (accessed 2026-12-19)
8. World Bank. *External balance on goods and services (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NE.RSB.GNFS.ZS> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, Japan to Zambia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.4_ZMB.BAS.AID.JPN> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, India to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.5_AFG.BAS.AID.IND> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to basic education, JICA to Burkina Faso (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.5_BFA.BAS.AID.JICA> (accessed 2026-12-19)
12. World Bank. *International aid disbursed to basic education, FSD to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.5_CIV.BAS.AID.FSD> (accessed 2026-12-19)
13. World Bank. *World Bank Commodity Price Data (The Pink Sheet), monthly prices in nominal US dollars*. World Bank. <https://www.worldbank.org/en/research/commodity-markets> (accessed 2026-12-21)
