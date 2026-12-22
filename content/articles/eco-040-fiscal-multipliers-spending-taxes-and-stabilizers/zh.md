---
lang: zh-CN
title: 财政乘数：支出、税收与自动稳定器
slug: fiscal-multipliers-spending-taxes-and-stabilizers
summary: >-
  财政乘数不是固定常数，而是“第一轮冲击 → 收入 → 消费 →
  再收入”的反馈链被漏损后的结果。政府购买、减税和转移支付的乘数不同，自动稳定器会在下行时自动缓冲，但开放经济、债务约束和供给瓶颈会改变最终效果。
---


> 读完这一篇，你能用边际消费倾向、税率和进口倾向算出支出乘数，区分政府购买、减税和转移支付的第一轮差别，并解释为什么“乘数 1.6”不是任何时点都成立的常数。

## 定义

**财政乘数**（fiscal multiplier）指政府购买、税收或转移支付每变化一个单位，均衡产出变化多少倍。政府购买直接进入总需求；减税和转移支付先增加可支配收入，再按边际消费倾向转化为消费[1]。**自动稳定器**（automatic stabilizers）是无需临时立法、随经济周期自动变化的税收和转移支付，例如累进所得税、失业保险和低收入补助[2]。

三者不是同一个乘数。政府购买的第一轮就是需求；减税的第一轮是收入，只有被消费的部分才成为需求；转移支付类似减税，但可能流向消费倾向更高或更低的家庭。财政刺激对产出和通胀的影响还取决于政策设计与经济状态，不能把单一乘数当成固定预测[3]。

## 直觉

假设政府多修 100 亿元道路。建筑公司拿到 100 亿元，支付工资、材料和利润；工人和供应商把其中一部分花掉，成为别人的收入；别人再花掉一部分，如此循环。每一轮都有一部分漏出：储蓄、税收和进口。

如果边际消费倾向是 0.6，税率是 0.2，进口倾向是 0.1，那么每一轮新增收入中，消费支出是 `0.6 × (1 − 0.2) = 0.48`，进口漏出 0.1，留下 0.38 进入下一轮。总乘数为：

`k = 1 / (1 − 0.48 + 0.1) = 1 / 0.62 ≈ 1.61`

100 亿元政府购买最终带来约 161 亿元产出。若减税 50 亿元，第一轮可支配收入增加 50 亿元，消费增加 `0.6 × 50 = 30` 亿元；之后按同样反馈链滚动，总需求增加约 `30 / 0.62 ≈ 48` 亿元。减税乘数约 0.97，明显小于政府购买乘数。

自动稳定器的作用更隐蔽。经济下行、收入减少 100 亿元时，税收按 20% 自动减少 20 亿元，转移支付增加 5 亿元，可支配收入只减少 75 亿元，消费只减少 45 亿元；没有稳定器时，消费会减少 60 亿元。稳定器没有“新政策”，但会在下行时自动放缓冲。

## 正式表达

在封闭经济、比例税和线性消费的简化模型中，政府购买乘数为：

`k_G = 1 / (1 − c(1 − t) + m)`

其中 `c` 是边际消费倾向，`t` 是税率，`m` 是边际进口倾向。政府购买变化 `ΔG` 对产出的影响为 `ΔY = k_G × ΔG`。

减税乘数为：

`k_T = −c / (1 − c(1 − t) + m)`

即减税 `ΔT`（负数）带来 `ΔY = k_T × ΔT`。若减税 50 亿元，`ΔT = −50`，则 `ΔY = −0.6 / 0.62 × (−50) ≈ 48` 亿元。

转移支付乘数与减税相同，前提是转移支付被完全视为可支配收入且按同样消费倾向支出。若转移支付流向流动性约束更强的家庭，边际消费倾向可能更高，乘数更大；若流向储蓄率更高的家庭，乘数更小。

平衡预算乘数在简化模型中为：

`k_B = (1 − c) / (1 − c(1 − t) + m)`

政府购买和税收同时增加 1,000 亿元时，产出增加约 `0.4 / 0.62 × 1,000 ≈ 645` 亿元，而不是 1,000 亿元。

自动稳定器的缓冲强度可以写成：收入下降 `ΔY` 时，税收自动减少 `t × ΔY`，转移支付自动增加 `s × ΔY`，可支配收入变化为 `(1 − t + s) × ΔY`。稳定器越大，消费的第一次下降越小。

## 适用条件

1. **存在闲置产能。** 乘数在需求不足、资源闲置时较大；接近充分就业时，政府购买会推高价格和利率，乘数变小。
2. **家庭按收入消费。** 流动性约束强、储蓄少的家庭消费倾向高，乘数较大；高储蓄家庭拿到减税后可能先还债或储蓄。
3. **税率和进口漏出稳定。** 税率提高、进口倾向上升会降低乘数；开放小经济体乘数通常更小。
4. **货币政策不抵消。** 财政扩张若推高利率、挤出投资，净乘数下降；利率接近下限时，财政乘数通常更大。
5. **债务可持续。** 高债务国家扩张可能提高风险溢价，家庭和企业预期未来增税，从而压低当前消费。
6. **供给瓶颈不紧。** 建筑、设备、劳动力短缺时，支出会更多转化为价格上涨，而不是实际产出。

## 例子与计算

假设边际消费倾向 `c = 0.6`，税率 `t = 0.2`，边际进口倾向 `m = 0.1`。乘数分母为 `1 − 0.6 × 0.8 + 0.1 = 0.62`，政府购买乘数 `k_G = 1.61`。

政府购买 1,000 亿元，产出增加约 `1.61 × 1,000 = 1,610` 亿元。减税 500 亿元，第一轮消费增加 300 亿元，总产出增加约 `300 / 0.62 = 484` 亿元，乘数约 0.97。若把 500 亿元用于转移支付，且接受者消费倾向也是 0.6，效果与减税接近；若接受者消费倾向是 0.8，则第一轮消费增加 400 亿元，总产出增加约 `400 / 0.62 = 645` 亿元。

自动稳定器：经济下行使税前收入减少 1,000 亿元。税收减少 200 亿元，转移支付增加 50 亿元，可支配收入减少 750 亿元；消费减少 `0.6 × 750 = 450` 亿元。没有稳定器时，可支配收入减少 1,000 亿元，消费减少 600 亿元。稳定器把消费的第一轮下降从 600 亿元降到 450 亿元。

若进口倾向从 0.1 升到 0.2，分母变成 0.72，政府购买乘数降到 1.39，1,000 亿元支出只带来约 1,390 亿元产出。若经济接近充分就业，乘数还会进一步下降。

以上均为教学假设，不是真实财政数据。

## 把模型放进真实判断

这一节不再重复定义，而是把“财政乘数：支出、税收与自动稳定器”变成一张可以交给同事复核的判断表。先问支出有没有被闲置资源吸收。产出缺口接近零时，同样的政府支出更多表现为价格和进口，而不是实际产出。

1. **先定对象和口径。** 先问支出有没有被闲置资源吸收。产出缺口接近零时，同样的政府支出更多表现为价格和进口，而不是实际产出。 把主体、时间、单位、对照组写在表头，后面每个数字都必须能回溯到这四个字段。
2. **再算中间链。** 再拆支出结构：政府采购直接进入需求，转移支付先经过家庭资产负债表，减税则取决于边际消费倾向和受益人群。 不要只保留最终值；把每个乘数、折扣率与时点单独列栏，并在此处引用[5][6]。把每个乘数、折扣率和时点单独列栏，才能看出结论对哪一步最敏感。
3. **最后做压力测试。** 最后把自动稳定器单独列出。失业救济和累进税会在衰退时自动扩张，不需要议会重新投票，但也会在复苏时自动收紧。 至少改一个价格、一个时间窗口和一个制度假设，记录结论是否翻转。

## 数据与制度核对

把“财政乘数公式”与“支出、减税与转移支付”放在一起比较前，先做四项核对。第一，单位与分母是否一致；第二，名义与实际、季调与非季调是否已经统一；第三，样本是否受同一法律和会计规则约束；第四，能否用另一个独立来源重算数量级。

## 三个反例

1. **反例 1。** 把一国估计的乘数直接搬到另一国：进口依存度、税制、汇率 regime 和央行反应函数都不同。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。
2. **反例 2。** 只看联邦支出，忽略州和地方政府的同时紧缩；合并预算的净脉冲可能接近零。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。
3. **反例 3。** 用战后满目疮痍的样本估计正常时期的乘数，把重建需求误当成普遍规律。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。

三个反例共同指向一件事：模型给出的是条件命题，不是无条件预测。把条件写出来，读者才知道什么时候该用、什么时候该停。

## 决策清单

真正要用这篇文章做判断时，按下面五步走，并把每一步的输出留在纸上。

在《财政乘数：支出、税收与自动稳定器》中，先看这几条：
- **范围：** 我讨论的主体、市场和时期是什么，是否与来源样本一致？
- **度量：** 核心变量用水平值、比率还是指数，分母和基期是什么？
- **对照：** 如果没有这个事件或政策，最合理的反事实是什么？
- **敏感：** 哪个假设一改，结论就从“成立”变成“不成立”？
- **复核：** 另一个独立来源能否复算数量级，差异如何解释？

清单不能替代判断，但能防止把一句抽象结论直接搬到一个完全不同的场景。

## 与其他文章的接口

- 与 ECO-020 连读，分清“乘数公式”与“政策实施时滞”；公式给方向，时滞决定效果落在哪一年。
- 与 ECO-024 连读，检查刺激的受益分布；总额乘数高不等于每个家庭都同等受益。
- 与 FIN-042 连读，理解央行利率与财政发债的交互，避免把财政和货币当成两个独立旋钮。

把这些接口写进笔记，比单独记住一篇结论更有用：同一模块的知识点应该能互相校验，而不是各自成立、放在一起就矛盾。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-fm-mech-title fig-fm-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fm-mech-title">政府支出通过收入与消费循环形成乘数</title>
    <desc id="fig-fm-mech-desc">政府购买 1,000 亿元进入企业收入，支付工资和利润后成为家庭收入；家庭按 0.6 的边际消费倾向消费，缴纳 20% 税收并进口 10%，剩余 0.38 进入下一轮。循环总和约为 1,610 亿元。教学示意图。</desc>
    <rect x="14" y="46" width="118" height="74" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="70" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">政府购买</text>
    <text x="26" y="92" font-size="10" fill="var(--muted)" font-family="inherit">1,000 亿元</text>
    <text x="26" y="110" font-size="10" fill="var(--muted)" font-family="inherit">第一轮直接需求</text>
    <rect x="156" y="46" width="118" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="168" y="70" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">企业收入</text>
    <text x="168" y="92" font-size="10" fill="var(--muted)" font-family="inherit">工资、材料、利润</text>
    <text x="168" y="110" font-size="10" fill="var(--muted)" font-family="inherit">转为家庭收入</text>
    <rect x="298" y="46" width="148" height="74" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="310" y="70" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">家庭可支配收入</text>
    <text x="310" y="92" font-size="10" fill="var(--muted)" font-family="inherit">消费 0.6 × 0.8 = 0.48</text>
    <text x="310" y="110" font-size="10" fill="var(--muted)" font-family="inherit">税 0.2、进口 0.1</text>
    <line x1="132" y1="82" x2="156" y2="82" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="274" y1="82" x2="298" y2="82" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="164" width="432" height="58" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="188" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">下一轮：0.48 消费 − 0.10 进口 = 0.38 进入收入</text>
    <text x="28" y="210" font-size="10" fill="var(--muted)" font-family="inherit">循环总和 = 1 / (1 − 0.38) ≈ 1.61</text>
    <rect x="14" y="238" width="432" height="40" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="28" y="263" font-size="10.5" fill="var(--text)" font-family="inherit">1,000 亿元支出 → 约 1,610 亿元产出；税、储蓄、进口是漏出</text>
  </svg>
  <figcaption>图 1：政府支出的乘数机制链。第一轮是直接需求，之后每轮按消费倾向滚动，税收、储蓄和进口形成漏出；教学假设下 1,000 亿元支出带来约 1,610 亿元产出。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fm-calc-title fig-fm-calc-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fm-calc-title">1,000 亿元政府购买、500 亿元减税与转移支付的产出比较</title>
    <desc id="fig-fm-calc-desc">在 c=0.6、t=0.2、m=0.1 的假设下，政府购买乘数 1.61，1,000 亿元带来约 1,610 亿元产出；减税 500 亿元带来约 484 亿元；转移支付 500 亿元在消费倾向 0.6 时约 484 亿元，在 0.8 时约 645 亿元。教学柱状图。</desc>
    <line x1="90" y1="230" x2="420" y2="230" stroke="var(--border)" stroke-width="1.2"></line>
    <rect x="108" y="78" width="56" height="152" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="196" y="184" width="56" height="46" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <rect x="284" y="169" width="56" height="61" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <rect x="372" y="169" width="40" height="61" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <g fill="var(--text)" font-size="10" font-family="inherit" text-anchor="middle">
      <text x="136" y="70">1,610</text>
      <text x="224" y="176">484</text>
      <text x="312" y="161">645</text>
      <text x="392" y="161">484</text>
      <text x="136" y="250">政府购买</text>
      <text x="136" y="266">1,000 亿</text>
      <text x="224" y="250">减税</text>
      <text x="224" y="266">500 亿</text>
      <text x="312" y="250">转移支付</text>
      <text x="312" y="266">c=0.8</text>
      <text x="392" y="250">转移支付</text>
      <text x="392" y="266">c=0.6</text>
    </g>
    <text x="90" y="30" font-size="10.5" fill="var(--muted)" font-family="inherit">产出增量（亿元），c=0.6、t=0.2、m=0.1</text>
    <text x="90" y="292" font-size="10" fill="var(--muted)" font-family="inherit">同样的财政成本，第一轮直接进入需求决定乘数大小。</text>
  </svg>
  <figcaption>图 2：三种工具的产出对比。政府购买第一轮直接进入需求，乘数最大；减税和转移支付先经过可支配收入，再按消费倾向转化。转移支付乘数取决于接受者消费倾向。教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fm-stab-title fig-fm-stab-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fm-stab-title">自动稳定器如何缓冲收入下降</title>
    <desc id="fig-fm-stab-desc">税前收入下降 1,000 亿元时，20% 税率使税收自动减少 200 亿元，转移支付增加 50 亿元，可支配收入只减少 750 亿元；消费按 0.6 的倾向减少 450 亿元，而没有稳定器时消费减少 600 亿元。教学算例。</desc>
    <rect x="14" y="46" width="204" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="70" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">没有稳定器</text>
    <text x="28" y="94" font-size="10" fill="var(--muted)" font-family="inherit">收入 −1,000 亿元</text>
    <text x="28" y="116" font-size="10" fill="var(--muted)" font-family="inherit">消费 −600 亿元</text>
    <text x="28" y="134" font-size="10" fill="var(--muted)" font-family="inherit">需求直接下滑</text>
    <rect x="240" y="46" width="206" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="254" y="70" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">有自动稳定器</text>
    <text x="254" y="94" font-size="10" fill="var(--muted)" font-family="inherit">税收 −200 / 转移 +50</text>
    <text x="254" y="116" font-size="10" fill="var(--muted)" font-family="inherit">可支配收入 −750</text>
    <text x="254" y="134" font-size="10" fill="var(--muted)" font-family="inherit">消费 −450 亿元</text>
    <rect x="14" y="170" width="432" height="54" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="194" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">缓冲 = 150 亿元消费，不需要临时立法</text>
    <text x="28" y="214" font-size="10" fill="var(--muted)" font-family="inherit">累进税和失业保险随收入自动变化，下降时减税、增支。</text>
    <rect x="14" y="246" width="432" height="34" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="268" font-size="10" fill="var(--muted)" font-family="inherit">注意：稳定器缓冲需求，不修复供给；结构性失业需要别的工具。</text>
  </svg>
  <figcaption>图 3：自动稳定器的缓冲。收入下降时税收自动减少、转移支付自动增加，可支配收入和消费的第一次下降被缩小；教学算例，不是实际财政规模。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fm-boundary-title fig-fm-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-fm-boundary-title">财政乘数大小的六个边界条件</title>
    <desc id="fig-fm-boundary-desc">乘数取决于闲置产能、家庭消费倾向、税率与进口漏出、货币政策反应、债务可持续性和供给瓶颈。任一条改变，同样的 1,000 亿元支出可能产生完全不同的产出效果。教学检查表。</desc>
    <rect x="14" y="38" width="432" height="40" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="63" font-size="10.5" fill="var(--text)" font-family="inherit">1. 有闲置产能吗？有 → 乘数较大；接近充分就业 → 乘数小</text>
    <rect x="14" y="88" width="432" height="40" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="113" font-size="10.5" fill="var(--text)" font-family="inherit">2. 家庭受流动性约束吗？是 → 消费倾向高，乘数大</text>
    <rect x="14" y="138" width="432" height="40" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="163" font-size="10.5" fill="var(--text)" font-family="inherit">3. 税率和进口漏出高吗？高 → 乘数被压低</text>
    <rect x="14" y="188" width="432" height="40" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="213" font-size="10.5" fill="var(--text)" font-family="inherit">4. 货币政策会抵消吗？会 → 利率上升挤出投资</text>
    <rect x="14" y="238" width="432" height="40" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="263" font-size="10.5" fill="var(--text)" font-family="inherit">5. 债务可持续吗？高债务 → 风险溢价和增税预期</text>
    <rect x="14" y="288" width="432" height="28" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="307" font-size="10.5" fill="var(--text)" font-family="inherit">6. 供给瓶颈紧吗？紧 → 支出更多变成价格而非产出</text>
  </svg>
  <figcaption>图 4：乘数的边界。闲置产能、消费倾向、税率与进口、货币政策、债务和供给瓶颈共同决定乘数；教学检查表，不是固定系数表。</figcaption>
</figure>

## 常见误解

**“乘数是一个固定常数。”** 乘数随经济状态变化。资源闲置时较大，充分就业、进口漏出高或债务风险高时较小。把 1.6 当成永久参数会高估刺激效果。

**“减税 100 亿元等于政府购买 100 亿元。”** 减税先增加可支配收入，只有被消费的部分进入需求；政府购买第一轮就进入需求。两者乘数不同，转移支付还取决于接受者消费倾向。

**“自动稳定器会扩大赤字，所以不好。”** 经济下行时赤字扩大是稳定器的设计功能；强行平衡预算会加深衰退。判断财政立场要看结构性余额，而不是单看周期赤字。

**“财政扩张一定挤出投资。”** 挤出取决于利率反应和闲置产能。需求不足、利率不敏感时，挤出较小；接近充分就业时，挤出更明显。

**“乘数计算可以精确预测产出。”** 模型给出方向和政策排序，不是精确预测。预期、供给瓶颈、金融条件和统计口径都会造成误差。

<figure>
  <svg role="img" aria-labelledby="eco-040-zh-fig5-title eco-040-zh-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="eco-040-zh-fig5-title">参数扰动下的结果敏感性</title>
    <desc id="eco-040-zh-fig5-desc">以财政乘数公式为对象的四项教学情景：基准 100，折价上升、成本上升和时滞延长分别把结果压到 74、88 和 61。数字为教学假设，不是实测。</desc>
    <rect x="14" y="10" width="432" height="30" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">同一个模型，四个假设</text>
    <line x1="40" y1="236" x2="430" y2="236" stroke="var(--border)"></line>
    <rect x="54" y="94" width="58" height="142" fill="var(--accent)" opacity="0.55"></rect>
    <text x="83" y="86" text-anchor="middle" font-size="10" fill="var(--text)">100</text>
    <text x="83" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">基准</text>
    <rect x="152" y="131" width="58" height="105" fill="var(--accent)" opacity="0.65"></rect>
    <text x="181" y="123" text-anchor="middle" font-size="10" fill="var(--text)">74</text>
    <text x="181" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">折价 +10%</text>
    <rect x="250" y="111" width="58" height="125" fill="var(--accent)" opacity="0.75"></rect>
    <text x="279" y="103" text-anchor="middle" font-size="10" fill="var(--text)">88</text>
    <text x="279" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">成本 +10%</text>
    <rect x="348" y="150" width="58" height="86" fill="var(--accent)" opacity="0.8500000000000001"></rect>
    <text x="377" y="142" text-anchor="middle" font-size="10" fill="var(--text)">61</text>
    <text x="377" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">时滞 +2 季</text>
  </svg>
  <figcaption>图 5：参数扰动下的结果敏感性。 四项情景使用同一教学模型；柱高只说明方向和量级，不是统计估计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="eco-040-zh-fig6-title eco-040-zh-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="eco-040-zh-fig6-title">结论可用性矩阵</title>
    <desc id="eco-040-zh-fig6-desc">四项边界条件：把一国估计的乘数直接搬到另一国：进口依存度、税制、汇率 regime 和央行反应函数都不同。；只看联邦支出，忽略州和地方政府的同时紧缩；合并预算的净脉冲可能接近零。；用战后满目疮痍的样本估计正常时期的乘数，把重建需求误当成普遍规律。满足多数条件才可外推，否则降级为情景分析。</desc>
    <text x="230" y="40" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">先过边界，再谈结论</text>
    <rect x="24" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">条件大多成立</text>
    <foreignObject x="34" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">可以外推，但记录版本</div></foreignObject>
    <rect x="238" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">缺一项关键条件</text>
    <foreignObject x="248" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">降级为情景分析</div></foreignObject>
    <rect x="24" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">口径不一致</text>
    <foreignObject x="34" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">先重算，不比较</div></foreignObject>
    <rect x="238" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">机制方向相反</text>
    <foreignObject x="248" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">结论不可用</div></foreignObject>
  </svg>
  <figcaption>图 6：结论可用性矩阵。 矩阵是判断工具，不是概率估计；任一格落入右侧或下侧，都应先回到数据核对。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-040-centraldebt-7-zh-t wbf-eco-040-centraldebt-7-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-040-centraldebt-7-zh-t">中央政府债务总额占 GDP 比重：四国（1990—2025）</title>
<desc id="wbf-eco-040-centraldebt-7-zh-d">世界银行中央政府债务总额占 GDP 比重年度序列；1990—2025 年四国完整年度观测，共 36 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,172.0 52.9,167.0 63.7,164.2 74.6,160.3 85.4,159.6 96.3,158.4 107.1,157.8 118.0,160.5 128.9,162.7 139.7,168.1 150.6,174.6 161.4,175.8 172.3,178.7 183.1,181.2 194.0,185.1 204.9,185.7 215.7,188.1 226.6,191.7 237.4,186.4 248.3,179.5 259.1,179.5 270.0,178.7 280.9,177.3 291.7,179.4 302.6,181.0 313.4,177.1 324.3,177.0 335.1,178.4 346.0,179.5 356.9,179.3 367.7,160.8 378.6,165.9 389.4,174.0 400.3,173.1 411.1,169.9 422.0,168.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,215.3 52.9,214.7 63.7,212.8 74.6,210.0 85.4,208.7 96.3,206.6 107.1,206.2 118.0,204.5 128.9,202.5 139.7,204.4 150.6,203.7 161.4,204.6 172.3,200.3 183.1,201.1 194.0,200.6 204.9,200.6 215.7,203.8 226.6,205.6 237.4,206.0 248.3,207.3 259.1,207.9 270.0,207.7 280.9,207.6 291.7,208.6 302.6,208.3 313.4,208.4 324.3,209.3 335.1,208.5 346.0,209.9 356.9,209.7 367.7,208.0 378.6,209.0 389.4,211.1 400.3,209.2 411.1,206.5 422.0,207.3"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,199.5 52.9,200.4 63.7,199.4 74.6,195.1 85.4,190.6 96.3,148.6 107.1,149.5 118.0,148.6 128.9,147.0 139.7,149.4 150.6,149.4 161.4,152.3 172.3,150.4 183.1,150.2 194.0,146.9 204.9,145.4 215.7,145.5 226.6,144.1 237.4,134.2 248.3,118.5 259.1,112.0 270.0,101.0 280.9,98.3 291.7,103.1 302.6,95.5 313.4,97.6 324.3,90.2 335.1,86.4 346.0,89.4 356.9,87.8 367.7,56.7 378.6,66.3 389.4,105.9 400.3,107.8 411.1,112.6 422.0,111.1"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,190.2 52.9,187.5 63.7,185.7 74.6,183.8 85.4,184.6 96.3,184.7 107.1,185.1 118.0,187.4 128.9,190.0 139.7,193.0 150.6,196.9 161.4,180.0 172.3,178.7 183.1,176.7 194.0,176.3 204.9,176.4 215.7,177.4 226.6,177.2 237.4,170.1 248.3,159.6 259.1,151.6 270.0,147.6 280.9,144.0 291.7,142.6 302.6,142.4 313.4,142.0 324.3,140.3 335.1,141.1 346.0,139.8 356.9,138.4 367.7,117.2 378.6,122.7 389.4,127.5 400.3,125.8 411.1,124.5 422.0,123.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">208.4 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-2.4 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">加拿大</text>
<text x="138" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">瑞士</text>
<text x="228" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">英国</text>
<text x="318" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">美国</text>
</svg>
  <figcaption>图 7：中央政府债务总额占 GDP 比重：四国（1990—2025）。单位：% GDP；样本：1990—2025 年4国完整年度序列，共 36 个年度观测（加拿大、瑞士、英国、美国）；数据来源：World Bank Open Data（GC.DOD.TOTL.GD.ZS），见来源[15]；可复算数据表：docs/data-verification/wb-eco-040-centraldebt.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-040-gov-revenue-8-zh-t wbf-eco-040-gov-revenue-8-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-040-gov-revenue-8-zh-t">政府收入（不含赠款）占 GDP 比重：五国（1995—2024）</title>
<desc id="wbf-eco-040-gov-revenue-8-zh-d">世界银行政府收入（不含赠款）占 GDP 比重，1995—2024 年五国完整年度序列，共 30 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,172.4 55.1,174.3 68.2,174.2 81.3,176.2 94.4,171.3 107.5,172.4 120.6,179.6 133.7,180.5 146.8,176.3 159.9,185.7 173.0,186.8 186.1,188.6 199.2,190.4 212.3,188.2 225.4,180.4 238.6,187.7 251.7,184.1 264.8,182.2 277.9,181.0 291.0,181.0 304.1,181.6 317.2,182.2 330.3,181.1 343.4,179.0 356.5,177.2 369.6,178.0 382.7,180.3 395.8,184.6 408.9,186.5 422.0,180.3"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,70.5 55.1,62.7 68.2,63.6 81.3,66.1 94.4,61.8 107.5,69.3 120.6,66.5 133.7,71.6 146.8,76.2 159.9,75.8 173.0,74.8 186.1,72.7 199.2,76.6 212.3,76.9 225.4,81.8 238.6,70.7 251.7,72.9 264.8,65.9 277.9,59.4 291.0,57.9 304.1,60.0 317.2,61.6 330.3,56.7 343.4,59.4 356.5,70.0 369.6,72.8 382.7,75.9 395.8,69.4 408.9,83.9 422.0,81.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,91.9 55.1,89.8 68.2,79.0 81.3,106.3 94.4,103.0 107.5,118.5 120.6,119.7 133.7,122.6 146.8,124.0 159.9,127.5 173.0,129.7 186.1,121.3 199.2,113.2 212.3,110.9 225.4,103.8 238.6,105.4 251.7,107.9 264.8,97.2 277.9,93.7 291.0,95.7 304.1,96.6 317.2,96.0 330.3,99.6 343.4,100.6 356.5,94.4 369.6,90.4 382.7,92.5 395.8,98.7 408.9,102.7 422.0,95.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,173.0 55.1,175.0 68.2,177.1 81.3,173.7 94.4,172.5 107.5,174.3 120.6,173.1 133.7,182.6 146.8,186.5 159.9,184.5 173.0,178.8 186.1,175.0 199.2,169.8 212.3,197.5 225.4,215.3 238.6,199.9 251.7,203.8 264.8,204.2 277.9,188.4 291.0,185.4 304.1,191.4 317.2,194.5 330.3,195.2 343.4,189.7 356.5,189.1 369.6,178.4 382.7,171.5 395.8,174.5 408.9,174.9 422.0,175.6"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,104.2 55.1,65.0 68.2,118.6 81.3,127.0 94.4,129.6 107.5,141.8 120.6,138.6 133.7,137.4 146.8,138.4 159.9,153.4 173.0,147.7 186.1,144.6 199.2,140.9 212.3,145.9 225.4,161.4 238.6,157.4 251.7,153.0 264.8,151.3 277.9,153.7 291.0,154.9 304.1,153.4 317.2,150.9 330.3,145.4 343.4,141.0 356.5,140.7 369.6,136.3 382.7,127.5 395.8,142.8 408.9,129.1 422.0,128.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">46.7 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">22.8 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1995</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">德国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">法国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">意大利</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">西班牙</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">波兰</text>
</svg>
  <figcaption>图 8：政府收入（不含赠款）占 GDP 比重：五国（1995—2024）。单位：% GDP；样本：1995—2024 年5国完整年度序列，共 30 个年度观测（德国、法国、意大利、西班牙、波兰）；数据来源：World Bank Open Data（GC.REV.XGRT.GD.ZS），见来源[16]；可复算数据表：docs/data-verification/wb-eco-040-gov-revenue.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbd-eco-040-fiscal-balance-9-zh-t wbd-eco-040-fiscal-balance-9-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbd-eco-040-fiscal-balance-9-zh-t">一般政府收支差额占 GDP 比重：欧元区五国（2004—2022）</title>
<desc id="wbd-eco-040-fiscal-balance-9-zh-d">一般政府收入占 GDP 比重减去一般政府支出占 GDP 比重；正值表示收入大于支出，负值表示收支赤字。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,105.5 63.1,107.2 84.2,96.0 105.3,86.1 126.4,86.0 147.6,103.1 168.7,116.3 189.8,85.7 210.9,79.1 232.0,77.8 253.1,72.7 274.2,72.4 295.3,72.4 316.4,72.3 337.6,67.4 358.7,70.1 379.8,115.1 400.9,123.4 422.0,114.8"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,120.4 63.1,119.3 84.2,111.2 105.3,113.0 126.4,116.8 147.6,156.7 168.7,155.1 189.8,139.6 210.9,136.5 232.0,133.2 253.1,131.5 274.2,127.4 295.3,126.4 316.4,123.1 337.6,112.5 358.7,114.2 379.8,181.9 400.9,165.4 422.0,144.6"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,117.5 63.1,123.9 84.2,118.5 105.3,101.7 126.4,114.2 147.6,140.9 168.7,129.7 189.8,123.9 210.9,126.9 232.0,124.8 253.1,125.8 274.2,126.6 295.3,122.4 316.4,124.6 337.6,121.4 358.7,110.8 379.8,190.2 400.9,185.6 422.0,179.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,92.3 63.1,67.6 84.2,61.4 105.3,56.7 126.4,107.1 147.6,171.4 168.7,140.5 189.8,142.9 210.9,215.3 232.0,165.5 253.1,152.9 274.2,141.3 295.3,143.3 316.4,133.0 337.6,129.3 358.7,132.5 379.8,204.7 400.9,174.1 422.0,146.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,143.7 63.1,126.7 84.2,119.4 105.3,97.8 126.4,112.2 147.6,143.1 168.7,137.6 189.8,111.7 210.9,111.7 232.0,124.0 253.1,116.8 274.2,104.9 295.3,108.4 316.4,95.2 337.6,76.6 358.7,84.2 379.8,148.6 400.9,99.5 422.0,110.6"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">4.1 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-13.4 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2004</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2022</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">德国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">法国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">意大利</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">西班牙</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">波兰</text>
</svg>
  <figcaption>图 9：一般政府收支差额占 GDP 比重：欧元区五国（2004—2022）。单位：% GDP；样本：5国（德国、法国、意大利、西班牙、波兰）2004—2022 年完整年度序列，共 19 个年度观测；计算口径：一般政府收入占 GDP 比重（GC.REV.XGRT.GD.ZS）减去一般政府支出占 GDP 比重（GC.XPN.TOTL.GD.ZS）；数据来源：World Bank Open Data（GC.REV.XGRT.GD.ZS、GC.XPN.TOTL.GD.ZS），见来源[16][17]；可复算数据表：docs/data-verification/wb-eco-040-fiscal-balance.csv。</figcaption>
</figure>

<!-- flagship-topup-2026-11-25 -->
## 证据等级：这条结论能被谁复核

以“财政乘数公式”为例，来源通常能支持它是什么、由谁发布、按什么口径统计，却不能自动支持“换一个市场也会如此”。把第三层句子挑出来，读者才知道风险在哪里。

复核时至少找一个人独立走一遍第二层：给他原始数字和假设，看他能否得到同一个数量级。走不通，不是他不专业，而是文章缺了一步。

## 关联

- 与 **ECO-020 财政政策与乘数** 的关系：那一篇讲预算、赤字和稳定政策；这一篇拆开乘数公式、三种工具和自动稳定器。
- 与 **ECO-019 货币政策传导** 的关系：财政扩张的效果取决于货币政策是否抵消；利率、信贷和汇率渠道会改变净乘数。
- 与 **ECO-011 公共财政与税收** 的关系：税收结构影响可支配收入、消费倾向和自动稳定器强度。

## 练习

1. 概念辨别：政府购买、减税和转移支付的第一轮需求差别是什么？哪一个乘数通常最大？
2. 计算：c=0.7、t=0.2、m=0.1，政府购买乘数是多少？500 亿元支出带来多少产出？
3. 适用条件：某经济体接近充分就业、进口倾向高、央行正在加息。为什么同样 1,000 亿元支出的乘数可能远低于 1.6？
4. **口径压力测试。** 把“财政乘数公式”换成另一个来源的定义，列出两处差异，并判断结论是否仍成立。
5. **反事实推演。** 假如支出、减税与转移支付反向变化，写出最先改变的中间量和最终结论。
6. 结合《财政乘数：支出、税收与自动稳定器》：**数据核对。** 取文中一个数字，找到分母与基期；来源没给时，说明你怎样处理这个缺口。
7. 结合《财政乘数：支出、税收与自动稳定器》：**写作练习。** 用三句话向非专业读者解释结论，必须包含一个条件和一个反例。
8. **回源核对。** 回到来源[1]《Principles of Economics 3e, 30.4 Using Fiscal Policy to Fight Recession, Unemployment, and Inflation》，找出正文关于“财政乘数公式”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《财政乘数：支出、税收与自动稳定器》中哪一个结论需要重写。
9. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《财政乘数：支出、税收与自动稳定器》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
10. **来源复核（高阶）。** 在《财政乘数：支出、税收与自动稳定器》中，核心来源[1]《Principles of Economics 3e, 30.4 Using Fiscal Policy to Fight Recession, Unemployme…》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
11. **跨文综合（高阶）。** 本文「关联」指出：与 ECO-020 财政政策与乘数 的关系：那一篇讲预算、赤字和稳定政策；这一篇拆开乘数公式、三种工具和自动稳定器。请结合《财政乘数：支出、税收与自动稳定器》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**10.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 30.4 Using Fiscal Policy to Fight Recession, Unemployment, and Inflation》（https://openstax.org/books/principles-economics-3e/pages/30-4-using-fiscal-policy-to-fight-recession-unemployment-and-inflation，访问日期 2026-11-23），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**11.** 参考答案：与 ECO-020 财政政策与乘数 的关系：那一篇讲预算、赤字和稳定政策；这一篇拆开乘数公式、三种工具和自动稳定器。结合本文的核心内容：财政乘数（fiscal multiplier）指政府购买、税收或转移支付每变化一个单位，均衡产出变化多少倍。 作答时还应写出边界或反例：存在闲置产能。 乘数在需求不足、资源闲置时较大；接近充分就业时，政府购买会推高价格和利率，乘数变小。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-040-01"></div>

<div data-photo="PH-ECO-040-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 用于核对扩张性财政政策通过增加支出或减税移动总需求，以及支出工具与税收工具的选择差异；正文数字为教学示例。 |
| [2] OpenStax | 用于核对边际消费倾向、支出乘数与总需求反馈链的基本结构；正文把税率和进口倾向作为扩展漏出，不冒充原模型。 |
| [3] Board of Governors of the Federal Reserve System | 用于核对财政刺激对产出和通胀的影响取决于政策设计与经济状态，不能把单一乘数当成固定预测；正文不引用未核实的具体估计。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] World Bank Data | 用作“财政乘数公式”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [6] Federal Reserve Bank of St. Louis (FRED) | 用作“财政乘数公式”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Control of Corruption - Governance score (0-100)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行世界发展指标（WDI）“Regulatory Quality - Governance score (0-100)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行世界发展指标（WDI）“Political Stability - Governance estimate (approx. -2.5 to +2.5)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Taxes on exports (% of tax revenue)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Public spending on total education (% of total public spending)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Public spending on basic education (% of public spending on total education)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“Public recurrent spending on total education (% of total public recurrent spending)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [14] World Bank | 世界银行公开指标“Subsidies and other transfers (current LCU)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [15] 世界银行 | 用于展示四国中央政府债务负担的长期变化；该口径不含地方政府债务，不等同于一般政府总债务。 |
| [16] 世界银行 | 用于展示五国财政收入的长期规模与周期变化；该口径为一般政府收入且不含赠款，与财政收入结构表中的分项统计不同。 |
| [17] 世界银行 | 用于核对世界银行政府财政口径的一般政府收入数据；本文的收支差额图以该指标为正项，减去一般政府支出（GC.XPN.TOTL.GD.ZS），图注已写明公式与重叠年份窗口。 |

## 来源

1. OpenStax, *Principles of Economics 3e*, 30.4 Using Fiscal Policy to Fight Recession, Unemployment, and Inflation. https://openstax.org/books/principles-economics-3e/pages/30-4-using-fiscal-policy-to-fight-recession-unemployment-and-inflation
2. OpenStax, *Principles of Economics 3e*, 25.2 The Building Blocks of Keynesian Analysis. https://openstax.org/books/principles-economics-3e/pages/25-2-the-building-blocks-of-keynesian-analysis
3. Board of Governors of the Federal Reserve System, *FEDS 2010-43, The Effect of Fiscal Stimulus on Output and Inflation*. https://www.federalreserve.gov/pubs/feds/2010/201043/
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. World Bank. *GDP (current US$), indicator NY.GDP.MKTP.CD, metadata definition*. World Bank Data. <https://data.worldbank.org/indicator/NY.GDP.MKTP.CD>（访问日期：2026-11-25）
6. Federal Reserve Bank of St. Louis. *Real Potential Gross Domestic Product (GDPPOT), series notes*. Federal Reserve Bank of St. Louis (FRED). <https://fred.stlouisfed.org/series/GDPPOT>（访问日期：2026-11-25）
7. World Bank. *Control of Corruption - Governance score (0-100) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GOV_WGI_CC_SC>（访问日期：2026-12-19）
8. World Bank. *Regulatory Quality - Governance score (0-100) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GOV_WGI_RQ_SC>（访问日期：2026-12-19）
9. World Bank. *Political Stability - Governance estimate (approx. -2.5 to +2.5) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GOV_WGI_PV_EST>（访问日期：2026-12-19）
10. World Bank. *Taxes on exports (% of tax revenue) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.EXPT.ZS>（访问日期：2026-12-19）
11. World Bank. *Public spending on total education (% of total public spending) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/4.1_TOTAL.EDU.SPENDING>（访问日期：2026-12-19）
12. World Bank. *Public spending on basic education (% of public spending on total education) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/4.2_BASIC.EDU.SPENDING>（访问日期：2026-12-19）
13. World Bank. *Public recurrent spending on total education (% of total public recurrent spending) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/4.3_TOTAL.EDU.RECURRENT>（访问日期：2026-12-19）
14. World Bank. *Subsidies and other transfers (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.XPN.TRFT.CN>（访问日期：2026-12-19）
15. World Bank. *World Bank Open Data indicator GC.DOD.TOTL.GD.ZS: Central government debt, total (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/GC.DOD.TOTL.GD.ZS>（访问日期：2026-12-21）
16. World Bank. *World Bank Open Data indicator GC.REV.XGRT.GD.ZS: Revenue, excluding grants (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/GC.REV.XGRT.GD.ZS>（访问日期：2026-12-21）
17. World Bank. *World Bank Open Data indicator GC.XPN.TOTL.GD.ZS: Expense (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/GC.XPN.TOTL.GD.ZS>（访问日期：2026-12-21）
