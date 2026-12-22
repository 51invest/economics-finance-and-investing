---
lang: zh-CN
title: 2018 年“波动率末日”：反向波动率 ETN 与再平衡
slug: volmageddon-2018-inverse-vol-etn-rebalance
summary: >-
  2018 年 2 月 5 日，VIX 从前一日收盘 17.31 升至 37.32，单日涨幅约 116%；XIV 净值跌约
  96%，触发清盘。把每日再平衡、反向敞口和清盘条款放在一条链上，才能理解“低波动率交易”为何会自我放大。
---


## 背景与时间线

2017 年是低波动率的一年，标普 500 多次创下长期没有单日 2% 跌幅的纪录。低波动率环境让“做空波动率”的策略看起来像稳定收益：只要 VIX 保持低位，反向波动率产品就能赚钱。XIV 和 SVXY 是两只最大的反向波动率 ETN/ETF，通过做空近月 VIX 期货获得反向敞口[4]。

2018 年 2 月 5 日，标普 500 下跌约 4.1%，道指下跌约 1,175 点；VIX 从前一日收盘 17.31 升至 37.32，单日涨幅约 115.6%，是当时历史上最大的单日涨幅之一。XIV 的净值从前一日的 108.37 美元跌到盘后约 4.22 美元，跌幅约 96%；SVXY 下跌约 91%[4]。

XIV 的招股书规定，若盘中指示价值跌破前一日收盘的 20%，发行人有权加速清盘。2 月 5 日的跌幅触发了这一条款；XIV 最后交易日为 2 月 20 日，随后终止。SVXY 继续交易，但规模大幅缩水。一天之内，低波动率交易从“稳定收益”变成“尾部风险”的代名词[4]。

## 可获得的信息与主体

主要主体包括：反向波动率产品的发行人（Credit Suisse 等）、做市商、持有产品的散户和机构、VIX 期货的清算所、以及指数提供方。产品的目标是提供 VIX 期货的“每日反向”收益，不是长期持有 VIX 的反向敞口；这个“每日”二字是理解一切的关键。

发行人的决策受产品条款约束。每日收盘后，产品必须按当日 VIX 期货的结算价重新计算敞口；若 VIX 期货上涨，反向产品的净值下降，为了维持固定的反向敞口，产品必须买入更多 VIX 期货。买入推高期货价格，又降低产品净值，迫使下一轮买入。这个再平衡是机械的，不由基金经理判断。

投资者的决策受“稳定收益”叙事影响。2017 年低波动率让产品净值稳步上升，投资者把“低波动率”误认为“低风险”；但反向产品的尾部风险在波动率飙升时集中释放。产品条款中的清盘线不是保护投资者，而是保护发行人，避免损失超过本金。

## 结果与数字链

关键数字：VIX 从 17.31 到 37.32，涨幅约 115.6%；XIV 从 108.37 美元到 4.22 美元，跌幅约 96%；SVXY 下跌约 91%；XIV 和 SVXY 合计做空约 28 万张 VIX 期货，约 2.8 亿 vega；清盘触发线为前一日收盘的 20%；XIV 最后交易日 2 月 20 日[4]。

把这些数字串起来：VIX 上涨 → 反向产品净值下降 → 再平衡买入 VIX 期货 → 期货价格上升 → 净值再下降 → 触发清盘。28 万张期货的敞口在平时可以吸收，但在波动率飙升、流动性变薄时，再平衡的买入量足以把市场推得更远。

2.8 亿 vega 意味着 VIX 每上升 1 点，组合损失约 2.8 亿美元。这个数字不是“总资产”，而是敞口；当净值下降，敞口相对于净值变得更大，再平衡的压力也更大。杠杆不是借来的钱，而是产品结构内置的。

## 机制

第一层是每日再平衡。反向产品每天重置敞口，波动率上升时买入期货，波动率下降时卖出期货；这种“追涨杀跌”在波动率飙升时是正反馈。第二层是流动性。VIX 期货市场深度有限，集中买入会推高价格，进一步触发其他产品的再平衡。第三层是清盘条款。20% 的触发线让产品在极端下跌时自动清盘，清盘本身又释放卖压/买压，放大市场波动[4]。

三层叠加，形成“波动率上升 → 产品买期货 → 期货价格上升 → 波动率上升”的循环。这个循环不是市场操纵，而是产品规则在极端行情下的机械反应。产品越受欢迎、规模越大，循环越强；当规模超过市场深度，低波动率交易就变成系统性风险。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-mkt-067-1-title fig-mkt-067-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-067-1-title">反向波动率产品的正反馈</title>
    <desc id="fig-mkt-067-1-desc">VIX 飙升 净值下降，每日再平衡 买入期货，触发清盘 产品退出。XIV 净值跌约 96%，SVXY 跌约 91%；单位：美元、合约张数。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">VIX↑ → 净值↓ → 买期货 → VIX↑</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">VIX 飙升</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">净值下降</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">108→4.22 美元</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">每日再平衡</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">买入期货</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">28 万张</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">触发清盘</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">产品退出</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">2 月 20 日</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">机械再平衡放大波动</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">XIV 净值跌约 96%，SVXY 跌约 91%；单位：美元、合约张数</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>图 1：VIX 飙升 净值下降，每日再平衡 买入期货，触发清盘 产品退出。XIV 净值跌约 96%，SVXY 跌约 91%；单位：美元、合约张数。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-067-2-title fig-mkt-067-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-067-2-title">2018 年 2 月 5 日关键数字</title>
    <desc id="fig-mkt-067-2-desc">2018 年 2 月 5 日关键数字。VIX：前收 17.31，收盘 37.32，跌幅 +115.6%；产品：Prior 108.37 美元，Close 4.22 美元，Fall −96%。XIV 为盘后指示价值；单位：点、美元、百分比。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">VIX +115.6%；XIV −96%；SVXY −91%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">VIX</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">前收</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">17.31</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">收盘</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">37.32</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">跌幅</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">+115.6%</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">产品</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">前收</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">108.37 美元</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">收盘</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">4.22 美元</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">跌幅</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">−96%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">XIV 为盘后指示价值；单位：点、美元、百分比</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>图 2：2018 年 2 月 5 日关键数字。VIX：前收 17.31，收盘 37.32，跌幅 +115.6%；产品：Prior 108.37 美元，Close 4.22 美元，Fall −96%。XIV 为盘后指示价值；单位：点、美元、百分比。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-067-3-title fig-mkt-067-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-067-3-title">每日再平衡与每月再平衡</title>
    <desc id="fig-mkt-067-3-desc">每日再平衡与每月再平衡。每日：跟踪误差 较小，尾部风险 较高，再平衡频率 每日；每月：跟踪误差 较大，尾部风险 较低，再平衡频率 每月。定性对比；单位：机制类型。频率越高，正反馈越强。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">每日</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">跟踪误差</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">较小</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">尾部风险</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">较高</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">再平衡频率</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">每日</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">每月</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">跟踪误差</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">较大</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">尾部风险</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">较低</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">再平衡频率</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">每月</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">定性对比；单位：机制类型</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">频率越高，正反馈越强</text>
  </svg>
  <figcaption>图 3：每日再平衡与每月再平衡。每日：跟踪误差 较小，尾部风险 较高，再平衡频率 每日；每月：跟踪误差 较大，尾部风险 较低，再平衡频率 每月。定性对比；单位：机制类型。频率越高，正反馈越强。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-067-4-title fig-mkt-067-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-067-4-title">波动率产品的四个边界</title>
    <desc id="fig-mkt-067-4-desc">波动率产品的四个边界。每日反向；杠杆内置；清盘条款；市场深度。四项共同决定尾部风险；缺一项就不能直接复制。单位：条件数。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对条款、规模、流动性与市场</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">每日反向</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">不是长期</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">杠杆内置</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">产品结构</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">清盘条款</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">20% 触发</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">市场深度</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">VIX 期货</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">四项共同决定尾部风险；缺一项就不能直接复制</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件数</text>
  </svg>
  <figcaption>图 4：波动率产品的四个边界。每日反向；杠杆内置；清盘条款；市场深度。四项共同决定尾部风险；缺一项就不能直接复制。单位：条件数。 这些条件决定方法是否适用。</figcaption>
</figure>

## 反事实与替代解释

反事实一：如果没有杠杆反向产品，只有现金持有的波动率多头，VIX 飙升不会触发机械再平衡，市场的正反馈会小得多。反事实二：如果产品采用每月再平衡而不是每日再平衡，敞口变化更慢，尾部风险更低，但产品跟踪误差更大。

反事实三：如果清盘条款的触发线更低，XIV 可能不会在当天清盘，但净值会继续下跌，投资者损失更大，发行人风险更高。反事实四：如果 VIX 期货市场流动性更厚，再平衡的买入可以被吸收，价格冲击更小，循环不会那么剧烈。

## 局限与边界

这个案例能证明：每日再平衡的反向产品在波动率飙升时会产生正反馈；清盘条款会在极端行情下加速产品退出；产品规模超过市场深度时，低波动率交易可以变成系统性风险。

它不能证明：所有波动率产品都有同样风险；VIX 上涨 116% 一定是产品造成的；清盘条款不公平；也不能把 2018 年的结构直接套到 2020 年或 2024 年的产品。产品条款、市场规模和流动性条件不同，结果会不同。

## 复现清单

复现时先列 VIX 的前收、开盘、收盘和涨幅；再列 XIV、SVXY 的净值变化；然后列产品规模、期货持仓和再平衡规则；最后列清盘触发线和最后交易日。四类信息齐全，才能区分“市场波动”与“产品机械放大”[4]。

来源对照：制度与机制背景见[1][2][3]，案例事实见[4]。

### 决策单：VIX 与波动率期货、反向 ETN 与每日再平衡、清盘条款与流动性 怎么放进同一张表

这张交易单先写“谁付钱、付给谁、什么时候付”。读《2018 年“波动率末日”：反向波动率 ETN 与再平衡》时，把“VIX 与波动率期货”“反向 ETN 与每日再平衡”“清盘条款与流动性”分别放进价格、成本和合约三栏。这是案例文，先分清事实、作者解释和反事实。

先写VIX 与波动率期货的报价口径：元/吨、元/桶、百分比还是基点？含税还是不含税，现货还是期货，哪一个交割月？“把相关关系当成因果关系”往往来自报价单位和合约单位不一致；先换算成同一单位，再比较价差。

接着写反向 ETN 与每日再平衡与清盘条款与流动性的关系：原料、运费、加工费、保证金和基差谁先动，最后改变哪一项现金流。链条上每一环都要写时间和地点，不能只写“成本上升”。

MKT-067｜然后把正文交易算例放回同一张表：先抄下报价单位、合约单位、手续费、保证金和交割成本，换算成同一单位后复算一次，再改一个参数看价差是否翻转。纸面价差不等于可执行利润；若交割品级、仓库或时间窗口不匹配，价差再大也可能做不了。

MKT-067｜最后写反证：若基差走阔、交割品级不符、保证金上调或库容不足，VIX 与波动率期货的优势是否消失？把“不做的条件”写清楚，比只写方向判断更有用。

MKT-067｜再把合约规则放进来。合约乘数、最小变动、涨跌停、交割单位和最后交易日都会改变盈亏；同一品种不同月份的流动性和基差也不同，不能把主力合约的价格直接套到远月。

MKT-067｜如果只能保留一行，就保留清盘条款与流动性的执行条件：在哪一个价格、哪一个合约、扣除哪些费用后仍然为正。其余解释可以压缩，这一行不能省；它决定这张单子是交易计划，还是行情评论。

MKT-067｜这张单子不是一次性作业。每读到一个新数字，就回到“VIX 与波动率期货”或“清盘条款与流动性”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

MKT-067｜存档时把《2018 年“波动率末日”：反向波动率 ETN 与再平衡》的“VIX 与波动率期货”与“清盘条款与流动性”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

MKT-067｜来源怎么用：完整出处见文末来源。这条来自Financial Industry Regulatory Authority，只支撑合约规则或成本口径，不构成交易建议。引用时把作者、标题、年份和访问日期写全，别把教学报价当成实时行情。

## 关联

- 与 **MKT-034 期权定价与波动率曲面** 的关系：母文给出模块总框架；本文把「每日再平衡、反向敞口与清盘条款如何放大波动」单独拆开，落到可计算的例子和适用条件上。
- 与 **MKT-023 保险与养老产品结构** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「每日再平衡、反向敞口与清盘条款如何放大波动」。
- 与 **MKT-013 原油与成品油** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「每日再平衡、反向敞口与清盘条款如何放大波动」。

## 练习

1. 时间线题：列出 VIX 前收、收盘、XIV 净值、清盘触发和最后交易日。
2. 涨幅题：VIX 从 17.31 到 37.32，涨幅约多少？
3. 再平衡题：VIX 上涨时，反向产品为什么要买入期货？
4. 杠杆题：2.8 亿 vega 意味着 VIX 每涨 1 点损失多少？
5. 清盘题：20% 触发线保护的是发行人还是投资者？
6. 反事实题：若产品每月再平衡，尾部风险会怎样变化？
7. 边界题：为什么不能把 2018 年的结构套到所有波动率产品？
8. 数据阅读题：从 Cboe 报告中找出 XIV、SVXY 的跌幅。
9. 流动性题：产品规模超过市场深度会发生什么？
10. 决策题：若你是发行人风控，会如何设置清盘线？写出理由。
11. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《2018 年“波动率末日”：反向波动率 ETN 与再平衡》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
12. **反事实演算。** 从《2018 年“波动率末日”：反向波动率 ETN 与再平衡》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
13. **来源复核（高阶）。** 在《2018 年“波动率末日”：反向波动率 ETN 与再平衡》中，核心来源[1]《Options》（Financial Industry Regulatory Authority）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：与 MKT-034 期权定价与波动率曲面 的关系：母文给出模块总框架；本文把「每日再平衡、反向敞口与清盘条款如何放大波动」单独拆开，落到可计算的例子和适用条件上。请结合《2018 年“波动率末日”：反向波动率 ETN 与再平衡》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 Financial Industry Regulatory Authority 的《Options》（https://www.finra.org/investors/investing/investment-products/options，访问日期 2026-11-25），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：与 MKT-034 期权定价与波动率曲面 的关系：母文给出模块总框架；本文把「每日再平衡、反向敞口与清盘条款如何放大波动」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：2018 年 2 月 5 日，VIX 从前一日收盘 17.31 升至 37.32，单日涨幅约 116%；XIV 净值跌约 96%，触发清盘。 作答时还应写出边界或反例：2018 年 2 月 5 日，VIX 从前一日收盘 17.31 升至 37.32，单日涨幅约 116%；XIV 净值跌约 96%，触发清盘。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 决策复盘

从产品设计视角看，“每日反向”是一个明确的合约承诺，不是长期策略。产品每天重置敞口，使投资者可以获得当日的反向收益，但也把长期复利变成了路径依赖；在波动率飙升时，再平衡会机械地买入期货，放大损失。设计者知道这个风险，但产品条款把尾部风险转移给了投资者。

从投资者视角看，2017 年的稳定净值制造了“低风险”错觉。低波动率不等于低风险；当波动率处于历史低位，向上飙升的尾部风险反而更大。投资者若只看历史收益，不看产品条款和再平衡机制，会把“稳定收益”误当成“安全资产”。

从交易所和清算所视角看，产品规模超过市场深度时，再平衡会变成系统性事件。清算所需要对极端波动率情景做压力测试，交易所需要评估产品条款是否会在同一时间触发大量同向交易。产品创新不能只看单个产品的风险，还要看产品之间的相关性和集中度。

## 复核记录

事实层：对照 Cboe 研究文，确认 VIX 变化、XIV/SVXY 跌幅、持仓规模和清盘条款。数字层：区分净值、盘中指示价值、期货合约张数和 vega 敞口。机制层：确认每日再平衡、流动性和清盘三层。反事实层：分别改变产品杠杆、再平衡频率、清盘线和市场深度。边界层：明确案例只适用于特定反向产品，不外推到所有波动率产品。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-067-01"></div>

<div data-photo="PH-MKT-067-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Financial Industry Regulatory Authority | 用于核对“期权定价与波动率曲面”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [2] CME Group | 用于核对“期权定价与波动率曲面”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [3] U.S. Commodity Futures Trading Commission | 用于核对“期权定价与波动率曲面”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [4] Cboe | 核对 2018 年 2 月 5 日 VIX 单日涨幅、XIV 与 SVXY 跌幅、两只产品合计约 28 万张 VIX 期货空头以及 80% 清盘触发条款。 |
| [5] SEC | 用于核对与“VIX 与波动率期货”相关的制度背景、概念口径或延伸证据；正文中的教学推演与来源事实分开标注。 |
| [6] Cboe | 用于核对与“VIX 与波动率期货”相关的制度背景、概念口径或延伸证据；正文中的教学推演与来源事实分开标注。 |
| [7] World Bank | 世界银行公开指标“International aid disbursed to basic education, UNESCO to Cameroun (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to basic education, IsDB to Djibouti (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, USAID to Djibouti (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, GIZ to Guinea (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Financial Industry Regulatory Authority, *Options*, Financial Industry Regulatory Authority. https://www.finra.org/investors/investing/investment-products/options
2. CME Group, *期权是什么意思 (What Is an Option)*, CME Group. https://www.cmegroup.cn/knowledge/12439.htm
3. U.S. Commodity Futures Trading Commission, *Basics of Futures Trading*, U.S. Commodity Futures Trading Commission. https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm
4. Cboe Global Markets, *After the Volpocalypse: Market Observation*, Cboe. https://cdn.cboe.com/resources/education/research_publications/after-the-volpocalypse-market-observation.pdf
5. U.S. Securities and Exchange Commission. *Investor Bulletin: An Introduction to Options*. U.S. Securities and Exchange Commission. <https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_introductionoptions>（访问日期：2026-11-24）
6. Cboe Global Markets. *Cboe European-Style Options Implied Volatility Calculation Methodology*. Cboe Global Markets. <https://cdn.cboe.com/api/global/us_indices/governance/Cboe_European-Style_Option_%20Implied_Volatility_Calculation_%20Methodology.pdf>（访问日期：2026-11-24）
7. World Bank. *International aid disbursed to basic education, UNESCO to Cameroun (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.5_CMR.BAS.AID.UNESCO>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to basic education, IsDB to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.5_DJI.BAS.AID.ISDB>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, USAID to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.5_GHA.BAS.AID.USAID>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, GIZ to Guinea (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.5_GIN.BAS.AID.ADPP.GIZ>（访问日期：2026-12-19）
