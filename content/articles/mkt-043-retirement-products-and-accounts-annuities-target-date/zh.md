---
lang: zh-CN
title: 养老产品与账户：年金、目标日期与税优
slug: retirement-products-and-accounts-annuities-target-date
summary: >-
  养老产品解决的是“退休后还有没有现金流”，账户解决的是“钱在哪个税制容器里”。年金把储蓄变成终身收入，目标日期基金把配置随年龄下滑，税优账户则把缴费和领取的时点重新排列。
---


## 定义

**年金**（annuity）是保险公司按合约把一笔资金或一系列缴费转换成定期或终身给付的产品。**目标日期基金**（target-date fund）按预设下滑路径随退休日期临近降低股票比例。**税优账户**（tax-advantaged account）如 IRA、401(k) 或中国个人养老金账户，在缴费、增值或领取环节提供税收优惠[1][2]。

## 直觉

退休规划像一场长跑：年金是“终点线后的补给站”，目标日期基金是“配速表”，税优账户是“补给站的免税通道”。三者解决不同问题：年金管长寿风险，目标日期基金管配置漂移，税优账户管税务时点。把它们混为一谈，容易只看收益率。

## 正式表达

年金现值可以写成：

$$
PV = \sum_{t=1}^{T} \frac{P}{(1+r)^t}
$$

其中 \(P\) 是每期给付，\(r\) 是折现率，\(T\) 是给付期数。若一次性缴保费 \(PV\)，领取率约为 \(P/PV\)。目标日期基金则用下滑路径 \(w_{stock}(t)\) 描述股票权重随年龄下降；税优账户用税前/税后收益率比较。

## 适用条件

第一，退休目标与现金流需求清楚；第二，年金条款与领取方式可读；第三，目标日期基金的下滑路径与风险承受匹配；第四，税优账户的缴费限额与领取规则明确；第五，费用与通胀假设合理；第六，长寿风险与遗属需求已考虑。

## 例子

假设 60 岁一次性投入 100 万元，年金每年给付 6 万元、折现率 4%、给付 20 年。年金现值约 \(6 \times 13.59 = 815,400\) 元；若保费 100 万元，简单领取率 6%，但现值低于保费，差额是保险成本与长寿保护。数字为教学假设，实际以产品条款为准。

## 常见误解

第一，“年金收益一定低”：年金买的是长寿保险，不是纯收益。第二，“目标日期基金自动安全”：下滑路径仍可能不够保守。第三，“税优账户一定划算”：若领取税率高于缴费税率，优势可能消失。第四，“养老产品可以互相替代”：年金、基金和账户解决不同风险[3]。

## 延伸判读

养老产品的比较不能只比费率，而要把“长寿风险、序列收益和税”放在同一张现金流表上。年金把一部分储蓄转成终身收入，代价是失去流动性和部分遗产；目标日期基金用下滑路径管理临近退休的风险，但不保证收入；税优账户改变缴费和领取的时点价值。一个可复现的检查是：把退休后支出分成必需、可选和医疗三层，分别匹配终身收入、组合提款和应急现金；再测退休头三年收益为负时，三种工具的提款顺序是否仍能覆盖必需支出。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-mkt-043-1-title fig-mkt-043-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-043-1-title">储蓄到退休收入的机制链</title>
    <desc id="fig-mkt-043-1-desc">缴费 100 万，配置 下滑路径，领取 6 万/年。100 万保费、每年 6 万、20 年、折现率 4% 时现值约 815,400 元。单位：元与百分比，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">PV=ΣP/(1+r)^t</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">缴费</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">100 万</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">税前/税后</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">限额</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">配置</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">下滑路径</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">目标日期</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">风险</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">领取</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">6 万/年</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">年金</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">税制</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">产品、配置与账户各管一段</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">100 万保费、每年 6 万、20 年、折现率 4% 时现值约 815,400 元</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：元与百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 1：缴费 100 万，配置 下滑路径，领取 6 万/年。100 万保费、每年 6 万、20 年、折现率 4% 时现值约 815,400 元。单位：元与百分比，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-043-2-title fig-mkt-043-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-043-2-title">年金现值算例</title>
    <desc id="fig-mkt-043-2-desc">年金现值算例。20 年给付：给付 6 万/年，现值约 815,400 元，风险 长寿；终身给付：Payment 6 万/年，PV 更高，Risk 更长。终身给付的现值取决于预期寿命与折现率；年金的核心是长寿保护。单位：元，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">6×13.59≈815,400 元</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">20 年给付</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">给付</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6 万/年</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">现值</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">815,400 元</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">风险</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">长寿</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">终身给付</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">给付</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6 万/年</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">现值</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">更高</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">风险</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">更长</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">终身给付的现值取决于预期寿命与折现率；年金的核心是长寿保护</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：元，数字为教学假设</text>
  </svg>
  <figcaption>图 2：年金现值算例。20 年给付：给付 6 万/年，现值约 815,400 元，风险 长寿；终身给付：Payment 6 万/年，PV 更高，Risk 更长。终身给付的现值取决于预期寿命与折现率；年金的核心是长寿保护。单位：元，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-043-3-title fig-mkt-043-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-043-3-title">年金与目标日期基金的功能对比</title>
    <desc id="fig-mkt-043-3-desc">年金与目标日期基金的功能对比。年金：解决 长寿收入，流动性 低，风险 保险公司；目标日期基金：解决 配置下滑，流动性 较高，风险 市场。年金把储蓄变成收入，基金把配置随时间调整；两者可以组合。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">年金</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">解决</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">长寿收入</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">流动性</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">低</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">风险</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">保险公司</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">目标日期基金</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">解决</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">配置下滑</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">流动性</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">较高</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">风险</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">市场</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">年金把储蓄变成收入，基金把配置随时间调整；两者可以组合</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：年金与目标日期基金的功能对比。年金：解决 长寿收入，流动性 低，风险 保险公司；目标日期基金：解决 配置下滑，流动性 较高，风险 市场。年金把储蓄变成收入，基金把配置随时间调整；两者可以组合。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-043-4-title fig-mkt-043-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-043-4-title">养老产品选择的 6 个条件</title>
    <desc id="fig-mkt-043-4-desc">养老产品选择的 6 个条件。目标清楚；条款可读；税制匹配；费用合理；通胀考虑；长寿覆盖。6 项缺一，产品可能解决错问题；是否合适取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对目标、条款、税制与长寿</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">目标清楚</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">支出/遗属</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">条款可读</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">领取/退保</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">税制匹配</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">缴费/领取</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">费用合理</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">管理/保险</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">通胀考虑</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">实际收入</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">长寿覆盖</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">终身/期限</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项缺一，产品可能解决错问题；是否合适取决于这些条件</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：养老产品选择的 6 个条件。目标清楚；条款可读；税制匹配；费用合理；通胀考虑；长寿覆盖。6 项缺一，产品可能解决错问题；是否合适取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

## 判读清单

养老产品还要看“领取顺序”的税与现金流效应：先领应税账户、后领税优账户，可能降低整体税负；年金领取时点也会影响遗属和通胀保护。比较产品时，应用同一退休支出路径和同一税率假设，分别模拟活到 85 岁、95 岁和 100 岁，而不是只看年化费率。

### 决策单：年金与终身收入、目标日期基金与下滑路径、税优账户与领取顺序 怎么放进同一张表

这张交易单先写“谁付钱、付给谁、什么时候付”。读《养老产品与账户：年金、目标日期与税优》时，把“年金与终身收入”“目标日期基金与下滑路径”“税优账户与领取顺序”分别放进价格、成本和合约三栏。这是概念文，先把定义和边界钉住，不急着找政策结论。

先写年金与终身收入的报价口径：元/吨、元/桶、百分比还是基点？含税还是不含税，现货还是期货，哪一个交割月？“把相关关系当成因果关系”往往来自报价单位和合约单位不一致；先换算成同一单位，再比较价差。

接着写目标日期基金与下滑路径与税优账户与领取顺序的关系：原料、运费、加工费、保证金和基差谁先动，最后改变哪一项现金流。链条上每一环都要写时间和地点，不能只写“成本上升”。

MKT-043｜然后把正文交易算例放回同一张表：先抄下报价单位、合约单位、手续费、保证金和交割成本，换算成同一单位后复算一次，再改一个参数看价差是否翻转。纸面价差不等于可执行利润；若交割品级、仓库或时间窗口不匹配，价差再大也可能做不了。

MKT-043｜最后写反证：若基差走阔、交割品级不符、保证金上调或库容不足，年金与终身收入的优势是否消失？把“不做的条件”写清楚，比只写方向判断更有用。

MKT-043｜再把合约规则放进来。合约乘数、最小变动、涨跌停、交割单位和最后交易日都会改变盈亏；同一品种不同月份的流动性和基差也不同，不能把主力合约的价格直接套到远月。

MKT-043｜如果只能保留一行，就保留税优账户与领取顺序的执行条件：在哪一个价格、哪一个合约、扣除哪些费用后仍然为正。其余解释可以压缩，这一行不能省；它决定这张单子是交易计划，还是行情评论。

MKT-043｜这张单子不是一次性作业。每读到一个新数字，就回到“年金与终身收入”或“税优账户与领取顺序”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

MKT-043｜存档时把《养老产品与账户：年金、目标日期与税优》的“年金与终身收入”与“税优账户与领取顺序”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

MKT-043｜来源怎么用：完整出处见文末来源。这条来自FINRA，只支撑合约规则或成本口径，不构成交易建议。引用时把作者、标题、年份和访问日期写全，别把教学报价当成实时行情。

## 边界算例：折现率、通胀与长寿的三情景账

文中假设 60 岁一次性投入 100 万元、每年给付 6 万元、给付 20 年。折现率 4% 时，年金现值约 81.54 万元；折现率降到 3%，现值升到 89.26 万元；升到 5%，现值降到 74.77 万元。保费仍是 100 万元，但“划不划算”的结论随折现率改变：4% 时现值低于保费，3% 时仍低于保费，5% 时差距更大。

| 折现率 | 20 年年金现值 | 与 100 万元保费差 |
| ---: | ---: | ---: |
| 3% | 89.26 万元 | -10.74 万元 |
| 4% | 81.54 万元 | -18.46 万元 |
| 5% | 74.77 万元 | -25.23 万元 |

把给付期延长到 25 年、折现率仍为 4%，现值升到 93.73 万元；若活到 90 岁，终身给付的现值会更高。长寿风险正是年金的核心：活得越久，固定期限年金的缺口越大，终身年金的相对价值越高。反过来，若只活到 75 岁，终身年金的遗产价值可能低于一次性投入。

通胀也不能忽略。每年 6 万元名义给付、通胀 2%、20 年后，实际购买力只有 6 / 1.02²⁰ ≈ 4.04 万元。若产品不随通胀调整，名义数字不变，实际生活水平下降。把通胀、折现率和寿命三个假设同时列在表上，才能判断“6% 领取率”是收益还是长寿保险的价格。

边界是：年金现值不是收益率，保费差额买的是长寿保护和保险公司的承诺；折现率越低、寿命越长，年金相对越值；通胀越高、流动性要求越强，固定名义给付越不值。只比“每年领多少”而不写这三个假设，比较没有意义。

## 关联

- 与 **MKT-027 养老产品与账户** 的关系：母文给出模块总框架；本文把「终身收入、下滑路径与税优容器如何匹配退休目标」单独拆开，落到可计算的例子和适用条件上。
- 与 **MKT-026 环境、运力与专业市场** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「终身收入、下滑路径与税优容器如何匹配退休目标」。
- 与 **INV-035 家庭资产负债表：人力资本、住房与养老** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「终身收入、下滑路径与税优容器如何匹配退休目标」。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 年金题：每年给付 6 万元、折现率 4%、20 年。年金现值约多少？
2. 账户题：缴费税率 20%、领取税率 30%。税优账户还可能划算吗？为什么？
3. 条件题：列出选择养老产品的三项条件，并说明每项如何影响决策。
4. 用本文的框架说明「年金与终身收入」与「目标日期基金与下滑路径」之间的因果链，并给出一个可观察指标。
5. 结合《养老产品与账户：年金、目标日期与税优》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. 结合《养老产品与账户：年金、目标日期与税优》：列出至少三项适用边界，并说明其中哪一项最容易被忽略。
7. 结合《养老产品与账户：年金、目标日期与税优》：构造一个反例，使本文的结论不成立；写清反例需要的条件。
8. 结合《养老产品与账户：年金、目标日期与税优》：如果只能保留一项检查，你会保留哪一项？说明它如何防止最严重的误判。
9. **反事实演算。** 从《养老产品与账户：年金、目标日期与税优》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
10. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“年金与终身收入”的常见误读，用一个反例或数量级估算说明它为什么不成立。
11. **来源复核（高阶）。** 在《养老产品与账户：年金、目标日期与税优》中，核心来源[1]《Annuities》（FINRA）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：与 MKT-027 养老产品与账户 的关系：母文给出模块总框架；本文把「终身收入、下滑路径与税优容器如何匹配退休目标」单独拆开，落到可计算的例子和适用条件上。请结合《养老产品与账户：年金、目标日期与税优》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 FINRA 的《Annuities》（https://www.finra.org/investors/investing/investment-products/annuities，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：与 MKT-027 养老产品与账户 的关系：母文给出模块总框架；本文把「终身收入、下滑路径与税优容器如何匹配退休目标」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：年金（annuity）是保险公司按合约把一笔资金或一系列缴费转换成定期或终身给付的产品。 作答时还应写出边界或反例：第一，退休目标与现金流需求清楚；第二，年金条款与领取方式可读；第三，目标日期基金的下滑路径与风险承受匹配；第四，税优账户的缴费限额与领取规则明确；第五，费用与通胀假设合理；第六，长寿风险与遗属需求已考虑。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-043-01"></div>

<div data-photo="PH-MKT-043-02"></div>

<div data-photo="PH-MKT-043-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] FINRA | 用于核对本文关于「养老产品与账户」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] Internal Revenue Service | 用于核对本文关于「养老产品与账户」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] Investor.gov | 用于核对本文关于「养老产品与账户」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] OpenStax | 用于核对本文关于「年金与终身收入」与「目标日期基金与下滑路径」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Account ownership at a financial institution or with a mobile-money-service provider, female (% of population ages 15+)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Annual freshwater withdrawals, agriculture (% of total freshwater withdrawal)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Annual freshwater withdrawals, domestic (% of total freshwater withdrawal)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Adjusted net national income (constant 2015 US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Adjusted net national income per capita (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. FINRA, *Annuities*, FINRA. https://www.finra.org/investors/investing/investment-products/annuities
2. U.S. Internal Revenue Service, *Retirement plans*, Internal Revenue Service. https://www.irs.gov/retirement-plans
3. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy, *Target Date Funds – Investor Bulletin*, Investor.gov. https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins/target-date-funds-investor-bulletin
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
7. World Bank. *Account ownership at a financial institution or with a mobile-money-service provider, female (% of population ages 15+) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FX.OWN.TOTL.FE.ZS>（访问日期：2026-12-19）
8. World Bank. *Annual freshwater withdrawals, agriculture (% of total freshwater withdrawal) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ER.H2O.FWAG.ZS>（访问日期：2026-12-19）
9. World Bank. *Annual freshwater withdrawals, domestic (% of total freshwater withdrawal) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ER.H2O.FWDM.ZS>（访问日期：2026-12-19）
10. World Bank. *Adjusted net national income (constant 2015 US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.NNTY.KD>（访问日期：2026-12-19）
11. World Bank. *Adjusted net national income per capita (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.NNTY.PC.CD>（访问日期：2026-12-19）
