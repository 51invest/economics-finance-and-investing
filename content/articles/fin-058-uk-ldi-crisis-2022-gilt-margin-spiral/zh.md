---
lang: zh-CN
title: 2022 英国 LDI 危机：保证金螺旋与养老金
slug: uk-ldi-crisis-2022-gilt-margin-spiral
summary: >-
  2022 年 9 月的迷你预算后，30 年期英国国债收益率在数周内升逾 270 个基点，杠杆 LDI
  基金被迫卖债补保证金。把收益率、抵押品和养老金负债放在一条时间线上，才能看清非银机构的杠杆如何变成系统性风险。
---


## 背景与时间线

2022 年 9 月 23 日，英国政府宣布一揽子减税和支出措施，市场对其财政可持续性产生怀疑。此后数日，长期英国国债收益率急升；到 10 月 14 日，30 年期国债收益率一度超过 5%，较 8 月 1 日上升逾 270 个基点，涨幅远大于同期美国国债和德国国债[5]。

收益率上升本身会提高养老金负债的折现率、降低负债现值，看似利好；但对使用杠杆的 LDI 基金，收益率上升意味着抵押品价值下降和保证金要求上升。基金必须迅速提供现金或卖出资产；当多家基金同时卖债，收益率进一步上升，形成“保证金螺旋”[5]。

9 月 28 日，英国央行宣布临时、定向购买长期国债，初始上限 650 亿英镑，实际在 9 月 28 日至 10 月 14 日买入 193 亿英镑（121 亿常规国债、72 亿指数挂钩国债）。干预后市场功能逐步恢复，央行在 11 月 29 日至 2023 年 1 月 12 日有序卖出，并获得约 38 亿英镑利润[5]。

## 可获得的信息与主体

主要主体包括：英国财政部、养老金监管机构、DB（确定给付）养老金计划、LDI 基金管理人、杠杆融资的银行、英国央行。养老金计划的目标是匹配长期负债，LDI 用衍生品和回购把长久期敞口放大，以较低资本占用复制国债的利率敏感度。

LDI 的决策不是“买不买国债”，而是“用多少杠杆复制久期”。杠杆越高，资本占用越低，但对收益率上升的容忍度也越低。基金通常持有国债或国债衍生品作为抵押品；当抵押品价值下降，融资方要求追加保证金，基金只能卖资产或向养老金计划要现金。

英国央行的决策面临两难：不干预，强制卖债可能演变为系统性金融危机；干预，则可能鼓励未来继续加杠杆。央行选择了临时、定向、按惩罚性价格购买，并明确限时，试图在稳定市场的同时不提供长期补贴。

## 结果与数字链

关键数字：30 年期国债收益率从 8 月 1 日到 10 月 14 日上升逾 270 个基点，峰值超过 5%；央行宣布上限 650 亿英镑，实际买入 193 亿英镑；常规国债 121 亿、指数挂钩 72 亿；卖出后利润约 38 亿英镑；监管机构要求 LDI 缓冲能承受 300—400 个基点的收益率变化[5]。

把这些数字串起来：财政公告 → 长期收益率上升 → 抵押品价值下降 → 保证金追加 → 基金卖债 → 收益率再上升。收益率上升 270 个基点，对一个杠杆 3 倍、久期 20 年的组合，抵押品价值损失可能超过资本的数倍；不卖债就追加保证金，卖债又压低价格。

650 亿英镑是“上限”，193 亿是“实际使用”，两者差距说明央行的“备用金”定价高于市场，只有最急迫的机构才会使用。这个设计减少了道德风险，但也意味着干预规模不是无限兜底。

## 机制

第一层是杠杆。LDI 用回购或衍生品复制长久期，资本占用小，但对抵押品价格敏感。第二层是抵押品。国债价格下跌，抵押品价值下降，融资方要求更多保证金或折扣。第三层是同步性。多家基金持有类似组合，同时卖债会放大价格下跌，触发更多保证金[5]。

三层叠加形成“抵押品—保证金—卖债”循环。收益率上升本来会降低养老金负债现值，但对杠杆基金，流动性冲击先到；如果基金有足够现金或缓冲，可以等待负债重估，不会被迫卖债。危机不是“养老金资不抵债”，而是“基金缺现金”。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-fin-058-1-title fig-fin-058-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-058-1-title">LDI 保证金螺旋</title>
    <desc id="fig-fin-058-1-desc">财政公告 收益率上升，抵押品下降 追加保证金，强制卖债 央行干预。30 年期国债收益率升逾 270 个基点；央行实际买入 193 亿英镑；单位：基点、亿英镑。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">收益率↑ → 抵押品↓ → 保证金↑ → 卖债 → 收益率↑</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">财政公告</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">收益率上升</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">270 个基点</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">抵押品下降</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">追加保证金</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">650 亿上限</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">强制卖债</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">央行干预</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">193 亿买入</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">收益率上升先冲击流动性，再影响负债</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">30 年期国债收益率升逾 270 个基点；央行实际买入 193 亿英镑；单位：基点、亿英镑</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>图 1：财政公告 收益率上升，抵押品下降 追加保证金，强制卖债 央行干预。30 年期国债收益率升逾 270 个基点；央行实际买入 193 亿英镑；单位：基点、亿英镑。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-058-2-title fig-fin-058-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-058-2-title">央行干预的规模与价格</title>
    <desc id="fig-fin-058-2-desc">央行干预的规模与价格。宣布：规模 650 亿英镑，期限 13 个工作日，结果 市场稳定；实际：Size 193 亿英镑，Window 9/28—10/14，Result 38 亿利润。上限与实际使用的差额说明干预按惩罚性价格执行；单位：亿英镑、工作日。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">上限 650 亿；实际 193 亿；利润 38 亿</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">宣布</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">规模</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">650 亿英镑</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">期限</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">13 个工作日</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">市场稳定</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">实际</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">规模</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">193 亿英镑</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">期限</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">9/28—10/14</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">38 亿利润</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">上限与实际使用的差额说明干预按惩罚性价格执行；单位：亿英镑、工作日</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>图 2：央行干预的规模与价格。宣布：规模 650 亿英镑，期限 13 个工作日，结果 市场稳定；实际：Size 193 亿英镑，Window 9/28—10/14，Result 38 亿利润。上限与实际使用的差额说明干预按惩罚性价格执行；单位：亿英镑、工作日。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-058-3-title fig-fin-058-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-058-3-title">养老金负债与 LDI 基金流动性</title>
    <desc id="fig-fin-058-3-desc">养老金负债与 LDI 基金流动性。养老金负债：收益率上升 折现率上升，影响 负债现值下降，时间尺度 长期；LDI 基金：收益率上升 抵押品下降，影响 保证金缺口，时间尺度 数日。定性对比；单位：机制与时间尺度。两本账不能混为一谈。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">养老金负债</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">收益率上升</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">折现率上升</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">影响</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">负债现值下降</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">时间尺度</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">长期</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">LDI 基金</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">收益率上升</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">抵押品下降</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">影响</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">保证金缺口</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">时间尺度</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">数日</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">定性对比；单位：机制与时间尺度</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">两本账不能混为一谈</text>
  </svg>
  <figcaption>图 3：养老金负债与 LDI 基金流动性。养老金负债：收益率上升 折现率上升，影响 负债现值下降，时间尺度 长期；LDI 基金：收益率上升 抵押品下降，影响 保证金缺口，时间尺度 数日。定性对比；单位：机制与时间尺度。两本账不能混为一谈。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-058-4-title fig-fin-058-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-058-4-title">LDI 案例的四个边界</title>
    <desc id="fig-fin-058-4-desc">LDI 案例的四个边界。杠杆较高；抵押品长久期；缓冲不足；央行可干预。四项共同决定螺旋是否启动；缺一项就不能直接外推。单位：条件数。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对杠杆、抵押品、缓冲与干预</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">杠杆较高</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">回购/衍生品</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">抵押品长久期</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">国债</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">缓冲不足</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">300—400bp</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">央行可干预</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">临时定向</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">四项共同决定螺旋是否启动；缺一项就不能直接外推</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件数</text>
  </svg>
  <figcaption>图 4：LDI 案例的四个边界。杠杆较高；抵押品长久期；缓冲不足；央行可干预。四项共同决定螺旋是否启动；缺一项就不能直接外推。单位：条件数。 这些条件决定方法是否适用。</figcaption>
</figure>

## 反事实与替代解释

反事实一：如果 LDI 基金杠杆更低、缓冲更大，能承受 300—400 个基点以上的收益率上升，就不需要在同一周卖债，螺旋不会启动。反事实二：如果财政公告同时给出可信的中期财政约束，市场对长期国债的风险溢价上升更小，收益率冲击会更温和。

反事实三：如果英国央行在 9 月 26 日就提供流动性支持，基金不必在最低点卖债，但道德风险更高，未来杠杆可能更大。反事实四：如果养老金监管要求基金持有更多独立流动性缓冲，而不是依赖养老金计划的现金注入，强制卖债的同步性会下降。

## 局限与边界

这个案例能证明：杠杆非银机构在抵押品价格快速下跌时，会通过保证金和强制卖债把冲击放大到核心国债市场；临时、定向、惩罚性价格的央行干预可以打断螺旋；养老金负债和基金流动性是两本账，不能混为一谈。

它不能证明：所有 LDI 基金都资不抵债；央行干预总是有效；收益率上升只对养老金有害；也不能把英国的制度安排直接套到其他国家。案例的关键是杠杆、抵押品和同步性，而不是“养老金一定安全”或“监管一定失职”。

## 复现清单

复现时先列日期：财政公告、收益率峰值、央行干预、干预结束。再列三个数字：收益率变化、央行购买上限、实际购买。然后列杠杆、抵押品折扣和缓冲要求。最后写一个反事实和一个边界。缺任何一类，就会把“流动性危机”误写成“养老金破产”[5]。

来源对照：制度与机制背景见[1][2][3][4]，案例事实见[5]。

### 决策单：LDI 杠杆与抵押品、国债收益率与保证金、央行干预与道德风险 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《2022 英国 LDI 危机：保证金螺旋与养老金》时先问：现金流发生在哪一天，谁承担哪一段风险，“LDI 杠杆与抵押品”和“国债收益率与保证金”是不是同一口径？这是案例文，先分清事实、作者解释和反事实。

先写LDI 杠杆与抵押品：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？“把相关关系当成因果关系”往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写国债收益率与保证金与央行干预与道德风险的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-058｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-058｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-058｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-058｜如果只能保留一行，就保留央行干预与道德风险的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-058｜这张单子不是一次性作业。每读到一个新数字，就回到“LDI 杠杆与抵押品”或“央行干预与道德风险”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-058｜存档时把《2022 英国 LDI 危机：保证金螺旋与养老金》的“LDI 杠杆与抵押品”与“央行干预与道德风险”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-058｜来源怎么用：完整出处见文末来源。这条来自Basel Committee on Banking Supervision, Bank for International Settlements，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 关联

- 与 **FIN-031 监管法律与伦理** 的关系：母文给出模块总框架；本文把「国债收益率、杠杆和抵押品如何触发强制卖债」单独拆开，落到可计算的例子和适用条件上。
- 与 **FIN-030 金融稳定** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「国债收益率、杠杆和抵押品如何触发强制卖债」。
- 与 **HIS-034 战争融资与主权债务：国家能力的账** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「国债收益率、杠杆和抵押品如何触发强制卖债」。

## 练习

1. 时间线题：列出 mini-budget、收益率峰值、央行干预和干预结束四个日期。
2. 收益率题：30 年期国债收益率上升 270 个基点，等于多少个百分点？
3. 杠杆题：为什么杠杆越高，对抵押品价格下跌越敏感？
4. 保证金题：抵押品价值下降如何触发追加保证金？
5. 干预题：央行宣布 650 亿、实际买 193 亿，差额说明什么？
6. 反事实题：若 LDI 缓冲能承受 400 个基点，危机还会发生吗？
7. 边界题：为什么“收益率上升降低养老金负债现值”不等于养老金更安全？
8. 数据阅读题：从英国央行报告中找出购买规模和收益率变化。
9. 道德风险题：临时定向干预如何减少长期加杠杆激励？
10. 决策题：若你是养老金受托人，会先降杠杆还是先补现金？写出条件。
11. **图表解读。** 观察图 1“LDI 保证金螺旋”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
12. **反事实演算。** 从《2022 英国 LDI 危机：保证金螺旋与养老金》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
13. **来源复核（高阶）。** 在《2022 英国 LDI 危机：保证金螺旋与养老金》中，核心来源[1]《Basel III: international regulatory framework for banks》（Bank for International Settlements）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：与 FIN-031 监管法律与伦理 的关系：母文给出模块总框架；本文把「国债收益率、杠杆和抵押品如何触发强制卖债」单独拆开，落到可计算的例子和适用条件上。请结合《2022 英国 LDI 危机：保证金螺旋与养老金》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 Bank for International Settlements 的《Basel III: international regulatory framework for banks》（https://www.bis.org/bcbs/basel3.htm，访问日期 2026-11-25），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：与 FIN-031 监管法律与伦理 的关系：母文给出模块总框架；本文把「国债收益率、杠杆和抵押品如何触发强制卖债」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：2022 年 9 月的迷你预算后，30 年期英国国债收益率在数周内升逾 270 个基点，杠杆 LDI 基金被迫卖债补保证金。 作答时还应写出边界或反例：2022 年 9 月的迷你预算后，30 年期英国国债收益率在数周内升逾 270 个基点，杠杆 LDI 基金被迫卖债补保证金。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 决策复盘

养老金受托人的决策不是“要不要对冲利率”，而是“用多少杠杆对冲”。完全不对冲，负债现值会随收益率下降而上升，养老金缺口扩大；完全用现金持有长期国债，资本占用太高。LDI 的初衷是用较少资本复制长久期，问题出在杠杆和流动性缓冲的平衡。

LDI 基金管理人的决策受抵押品约束。收益率上升时，基金持有的国债或衍生品抵押品价值下降，融资方要求追加保证金；基金可以向养老金计划要现金，也可以卖债。若养老金计划现金不足，卖债成为唯一选择；多家基金同时卖债，价格下跌，保证金再上升。

监管者的决策受“道德风险 vs 系统性风险”约束。若不出手，强制卖债可能冲击核心国债市场；若出手，未来 LDI 可能继续加杠杆。英国央行选择临时、定向、按惩罚性价格购买，并设定明确期限，试图把“救市场”与“救机构”分开。这个设计不是完美，但比无条件兜底更接近激励相容。

## 复核记录

事实层：对照英国央行报告，确认收益率变化、峰值、购买规模与期限。数字层：区分宣布上限 650 亿和实际购买 193 亿，不把上限当成实际投放。机制层：确认杠杆、抵押品和同步卖债三层。反事实层：分别改变杠杆、财政公告和央行时点。边界层：明确“养老金负债下降”不等于“基金流动性充足”。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-058-01"></div>

<div data-photo="PH-FIN-058-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Bank for International Settlements | Basel III 对银行提出最低资本标准，并要求银行相对于表内与表外活动维持稳定的资金来源。 |
| [2] U.S. Securities and Exchange Commission | 工作人员常见问题《Staff Responses to Questions About the Custody Rule》（2026-11-03 渲染浏览器取回，正文 66,093 字符；登记 URL 经 301 跳到规范页面 https://www.sec.gov/rules-regulations/staff-guidance/division-investment-management-frequently-asked-questions/staff-responses-questions-about-custody-rule）就规则适用与例外给出问答式解释，例如顾问可"keeping the originally signed subscription agreement (instead of the security itself) with a qualified custodian or having the custodian act as nominee for the limited partnership"来满足 206(4)-2(a)(1)。该页不讨论街名与名义持有的一般结构：street name、repledg、securities lending、corporate action、cut-off/cutoff、guarantee、title 词面命中均为 0（nominee 2 次、existence 1 次，都出现在私募证券问答的语境里）。 |
| [3] IOSCO | 证券监管有三项目标：保护投资者；确保市场公平、高效与透明；降低系统性风险。原则要求监管职责清晰、监管者独立并问责、拥有足够权力与资源；应避免、消除、披露或以其他方式管理利益冲突与激励错配；应发现并遏制操纵等不公平交易。 |
| [4] CFA Institute | 会员与考生须以诚信、胜任、勤勉与尊重对待公众、客户、雇主、同事与市场参与者；把投资专业诚信与客户利益置于个人利益之上；保持独立客观判断；不得利用重大非公开信息交易，不得操纵市场。 |
| [5] Bank of England | 核对 2022 年 8 月 1 日至 10 月 14 日 30 年期英国国债收益率上升逾 270 个基点、一度超过 5%，以及 LDI 基金保证金与强制卖债机制。 |
| [6] OECD 养老金体系 | 用于核对与“LDI 杠杆与抵押品”相关的制度背景、概念口径或延伸证据；正文中的教学推演与来源事实分开标注。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Net financial flows, multilateral (NFL, current US$)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to basic education, World Bank (including the Global Partnership for Education) to Sierra Leone (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, World Bank to Vietnam (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, World Bank to Tajikistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Brevet des colleges in Central African Republic, success rate (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Basel Committee on Banking Supervision, Bank for International Settlements, *Basel III: international regulatory framework for banks*, Bank for International Settlements. https://www.bis.org/bcbs/basel3.htm
2. U.S. Securities and Exchange Commission, Division of Investment Management, *Staff Responses to Questions About the Custody Rule*, U.S. Securities and Exchange Commission. https://www.sec.gov/divisions/investment/custody_faq_030510.htm
3. International Organization of Securities Commissions, *Objectives and Principles of Securities Regulation*, IOSCO. https://www.iosco.org/library/pubdocs/pdf/IOSCOPD561.pdf
4. CFA Institute, *Code of Ethics and Standards of Professional Conduct*, CFA Institute. https://www.cfainstitute.org/-/media/documents/ethics-in-practice/code_of_ethics_and_standards_of_professional_conduct_2024.pdf
5. Bank of England, *Financial Stability Report, December 2022*, Bank of England. https://www.bankofengland.co.uk/financial-stability-report/2022/december-2022
6. OECD. *Pensions at a Glance 2025: Architecture of national pension systems*. OECD Publishing. <https://www.oecd.org/en/publications/pensions-at-a-glance-2025_e40274c1-en/full-report/architecture-of-national-pension-systems_2850d0fe.html>（访问日期：2026-11-21）
7. World Bank. *Net financial flows, multilateral (NFL, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.NFL.MLAT.CD>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to basic education, World Bank (including the Global Partnership for Education) to Sierra Leone (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_SLE.BAS.AID.WB>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, World Bank to Vietnam (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_VNM.BAS.AID.WB>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, World Bank to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.9_TJK.BAS.AID.WB>（访问日期：2026-12-19）
11. World Bank. *Brevet des colleges in Central African Republic, success rate (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_CAF.BREVET.SUCC>（访问日期：2026-12-19）
