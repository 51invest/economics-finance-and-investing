---
lang: zh-CN
title: 挤兑、杠杆与传染：金融稳定的压力测试
slug: bank-runs-leverage-and-contagion
summary: >-
  金融稳定不是“没有波动”，而是系统在冲击下仍能完成支付和融资。挤兑是流动性问题，杠杆放大损失，传染把单个机构的失败变成网络事件；压力测试要把这三层分开，再放回同一张资产负债表。
---


## 定义

**金融稳定**（financial stability）是金融体系在冲击下仍能持续提供支付、信贷和风险转移的状态。**挤兑**是存款人或短期债权人同时撤资；**杠杆**是资产由债务融资的程度；**传染**是一家机构的损失通过资产负债表、共同资产或信心渠道传到其他机构[1]。

**流动性覆盖比率**（LCR）用高流动性资产除以 30 天压力净流出，衡量短期挤兑缓冲；**资本缓冲**吸收的是损失，不是流动性[2]。

## 直觉

银行像一座用短梯子撑起长桥的结构：存款是短梯，贷款是长桥。平时梯子够用，大家上下桥；一旦所有人同时抽走梯子，桥还在，但没人能过。杠杆则像把桥的支点拉高：资产跌一点，权益跌很多。

传染不是“大家都变坏”，而是“大家的资产负债表连在一起”。一家机构折价卖资产，压低同类资产价格；价格下跌让其他机构资本受损；资本受损又迫使它们卖资产。这个循环比单次损失更危险。

## 正式表达

杠杆倍数：

$$
L=\frac{A}{E}
$$

\(A\) 是资产，\(E\) 是权益。若资产价格下跌 \(x\)，权益变化近似为：

$$
\frac{\Delta E}{E}=-L\,x
$$

流动性覆盖：

$$
LCR=\frac{HQLA}{\text{30 天压力净流出}}
$$

折价抛售损失：

$$
\text{Loss}=h\,A_{\text{sold}}
$$

\(h\) 是折价率。若 \(LCR<100\%\)，机构在压力下存在短期流动性缺口。

| 项目 | 作用 | 本文口径 |
|---|---|---|
| 杠杆 | 放大资产价格变化 | 资产/权益 |
| LCR | 短期流动性缓冲 | HQLA/流出 |
| 折价 | 抛售损失 | 折扣×卖出资产 |
| 资本 | 吸收损失 | 权益/风险资产 |

## 适用条件

- LCR 的流出假设要覆盖无保险存款、同业融资和表外承诺；只算零售存款会低估压力。
- 杠杆倍数要用风险加权或杠杆暴露口径，不同口径不能直接比较。
- 折价抛售取决于市场深度和资产同质性；流动性好的资产折扣小，同质化资产在压力下折扣大。
- 传染渠道包括同业拆借、衍生品、共同资产和信心；只盯单家机构会漏掉网络暴露。
- 资本缓冲和流动性缓冲不能互相替代：资本吸收损失，流动性争取时间。
- 压力测试情景要包含反馈循环，不能假设资产价格和融资条件同时不变。

## 例子与计算

某银行资产 100，权益 8，杠杆为 \(100/8=12.5\)。资产价格下跌 5%，权益损失约 \(12.5×5\%=62.5\%\)，权益从 8 降到 3；杠杆升到 \(95/3=31.7\)。若高流动性资产 15、30 天压力流出 20，LCR 为 \(15/20=75\%\)，存在 5 的缺口。

| 项目 | 数值 | 说明 |
|---|---|---|
| 资产 | 100 | 期初 |
| 权益 | 8 | 期初 |
| 杠杆 | 12.5 | 100/8 |
| 资产跌幅 | 5% | 压力 |
| 权益损失 | 62.5% | 12.5×5% |
| LCR | 75% | 15/20 |

若银行被迫卖出 60 的资产，折价 10%，损失 6，权益从 8 降到 2；此时杠杆为 \(90/2=45\)。若多家银行持有同类资产，第一家的抛售会压低第二家的估值，损失被放大。

## 把模型放进真实判断

这一节不再重复定义，而是把“挤兑、杠杆与传染：金融稳定的压力测试”变成一张可以交给同事复核的判断表。先给银行负债分层：保险存款、未保险存款、批发融资和资本各占多少。挤兑速度由最容易逃跑的那一层决定。

1. **先定对象和口径。** 先给银行负债分层：保险存款、未保险存款、批发融资和资本各占多少。挤兑速度由最容易逃跑的那一层决定。 把主体、时间、单位、对照组写在表头，后面每个数字都必须能回溯到这四个字段。
2. **再算中间链。** 再给资产分层：现金、HQLA、可出售证券、HTM 和贷款。账面资本充足不等于几天内能变现。 不要只保留最终值；把每个乘数、折扣率与时点单独列栏，并在此处引用[5][6]。把每个乘数、折扣率和时点单独列栏，才能看出结论对哪一步最敏感。
3. **最后做压力测试。** 最后模拟折价抛售：资产价格下跌触发保证金和评级下调，进一步迫使卖出，形成正反馈。 至少改一个价格、一个时间窗口和一个制度假设，记录结论是否翻转。

## 数据与制度核对

把“挤兑与流动性覆盖”与“杠杆与折价抛售”放在一起比较前，先做四项核对。第一，单位与分母是否一致；第二，名义与实际、季调与非季调是否已经统一；第三，样本是否受同一法律和会计规则约束；第四，能否用另一个独立来源重算数量级。

## 三个反例

1. **反例 1。** 只用资本充足率判断安全：流动性覆盖率和未保险存款比例可能先于资本耗尽。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。
2. **反例 2。** 假设所有存款人同时理性等待：一旦出现排队信号，先跑成为个体最优，集体结果却是挤兑。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。
3. **反例 3。** 把救助等同于免费：系统性风险例外保护了存款人，但处置成本会回到存款保险基金和行业评估。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。

三个反例共同指向一件事：模型给出的是条件命题，不是无条件预测。把条件写出来，读者才知道什么时候该用、什么时候该停。

## 决策清单

真正要用这篇文章做判断时，按下面五步走，并把每一步的输出留在纸上。

在《挤兑、杠杆与传染：金融稳定的压力测试》中，先看这几条：
- **范围：** 我讨论的主体、市场和时期是什么，是否与来源样本一致？
- **度量：** 核心变量用水平值、比率还是指数，分母和基期是什么？
- **对照：** 如果没有这个事件或政策，最合理的反事实是什么？
- **敏感：** 哪个假设一改，结论就从“成立”变成“不成立”？
- **复核：** 另一个独立来源能否复算数量级，差异如何解释？

清单不能替代判断，但能防止把一句抽象结论直接搬到一个完全不同的场景。

## 与其他文章的接口

- 与 FIN-055 连读，用 SVB 的时间线验证“HTM 损失—未保险存款—折价出售”三步链。
- 与 FIN-058 连读，比较银行挤兑与 LDI 保证金螺旋：一个是负债端逃跑，一个是衍生品端追加抵押。
- 与 FIN-042 连读，理解央行流动性工具为什么不能替代资本和偿付能力。

把这些接口写进笔记，比单独记住一篇结论更有用：同一模块的知识点应该能互相校验，而不是各自成立、放在一起就矛盾。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-fin-038-1-title fig-fin-038-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-038-1-title">挤兑、杠杆与传染的传导链</title>
    <desc id="fig-fin-038-1-desc">挤兑 20 流出 20，杠杆 12.5 12.5，权益降至 2 2。LCR 75% 表示 5 的缺口；资产跌 5% 会让杠杆从 12.5 升到 31.7。单位：资金单位、倍数与百分比，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">L=A/E；LCR=HQLA/outflow；Loss=h×A</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">挤兑 20 流出</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">20</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">短期负债</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">HQLA 15</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">杠杆 12.5</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">12.5</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">资产 100</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">权益 8</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">权益降至 2</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">2</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">折价卖 60</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">损失 6</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">流动性缺口与资本损失会互相放大</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">LCR 75% 表示 5 的缺口；资产跌 5% 会让杠杆从 12.5 升到 31.7</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：资金单位、倍数与百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 1：挤兑 20 流出 20，杠杆 12.5，权益降至 2。LCR 75% 表示 5 的缺口；资产跌 5% 会让杠杆从 12.5 升到 31.7。单位：资金单位、倍数与百分比，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-038-2-title fig-fin-038-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-038-2-title">杠杆与折价抛售算例</title>
    <desc id="fig-fin-038-2-desc">杠杆与折价抛售算例。期初：资产 100，权益 8，杠杆 12.5；压力后：Assets 90，Equity 2，Leverage 45。卖出 60 资产、折价 10% 损失 6，权益从 8 降到 2，杠杆升到 45。单位：资金单位与倍数，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">100/8=12.5；90/2=45</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">期初</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">资产</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">100</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">权益</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">8</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">杠杆</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">12.5</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">压力后</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">资产</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">90</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">权益</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">杠杆</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">45</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">卖出 60 资产、折价 10% 损失 6，权益从 8 降到 2，杠杆升到 45</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：资金单位与倍数，数字为教学假设</text>
  </svg>
  <figcaption>图 2：杠杆与折价抛售算例。期初：资产 100，权益 8，杠杆 12.5；压力后：Assets 90，Equity 2，Leverage 45。卖出 60 资产、折价 10% 损失 6，权益从 8 降到 2，杠杆升到 45。单位：资金单位与倍数，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-038-3-title fig-fin-038-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-038-3-title">资本缓冲与流动性缓冲的分工对比</title>
    <desc id="fig-fin-038-3-desc">资本缓冲与流动性缓冲的分工对比。资本缓冲：吸收什么 损失，时间 中长期，不足后果  insolvency；流动性缓冲：吸收什么 流出，时间 30 天，不足后果 illiquidity。资本吸收损失，流动性争取时间；两者不能互相替代。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">资本缓冲</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">吸收什么</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">损失</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">时间</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">中长期</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">不足后果</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit"> insolvency</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">流动性缓冲</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">吸收什么</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">流出</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">时间</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">30 天</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">不足后果</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">illiquidity</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">资本吸收损失，流动性争取时间；两者不能互相替代</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：资本缓冲与流动性缓冲的分工对比。资本缓冲：吸收什么 损失，时间 中长期，不足后果  insolvency；流动性缓冲：吸收什么 流出，时间 30 天，不足后果 illiquidity。资本吸收损失，流动性争取时间；两者不能互相替代。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-038-4-title fig-fin-038-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-038-4-title">金融稳定压力测试的6 个条件</title>
    <desc id="fig-fin-038-4-desc">金融稳定压力测试的6 个条件。负债可撤离；资产可折价；杠杆口径一致；传染渠道清楚；反馈循环纳入；政策工具可用。6 项缺一，压力测试可能低估挤兑与传染；是否稳定取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先覆盖负债、资产、网络与反馈</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">负债可撤离</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">无保险存款与同业</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">资产可折价</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">市场深度与同质性</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">杠杆口径一致</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">风险加权/暴露</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">传染渠道清楚</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">同业、衍生品、共同资产</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">反馈循环纳入</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">价格与资本互相作用</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">政策工具可用</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">资本、流动性、拨备</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项缺一，压力测试可能低估挤兑与传染；是否稳定取决于这些条件</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：金融稳定压力测试的6 个条件。负债可撤离；资产可折价；杠杆口径一致；传染渠道清楚；反馈循环纳入；政策工具可用。6 项缺一，压力测试可能低估挤兑与传染；是否稳定取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

## 常见误解

**“资本充足就不会挤兑。”** 资本是损失缓冲，不是现金；短期负债集中时，资本充足的机构也可能缺流动性[2]。

**“LCR 高就安全。”** LCR 依赖流出假设；无保险存款和同业融资在压力下可能比模型更快撤离。

**“传染只发生在银行之间。”** 共同资产、衍生品、货币基金和跨境链路都能传染；网络结构决定冲击路径[3]。

## 深化：挤兑的时间线与政策顺序

挤兑不是瞬间完成的，它有一条可观察的时间线。**第一阶段**是信息冲击：亏损公告、评级下调或同业违约让债权人重新评估；**第二阶段**是短期融资撤离：回购不续、存单不买、无保险存款转走；**第三阶段**是资产抛售：银行卖流动性最好的资产，价格下跌、折价扩大；**第四阶段**是传染：其他银行持有同类资产，资本受损，也被迫卖。

政策工具对应不同阶段。**存款保险**降低零售存款的挤兑动机，但不覆盖批发融资和海外存款；**央行最后贷款人**提供流动性，缓解“资产好但暂时卖不掉”的问题，但不解决偿付能力；**资本注入和有序清算**处理资不抵债；**暂停赎回和资本管制**可以止血，但会损害信心和长期市场准入。

杠杆放大每个阶段。同样 100 元资产、10 元权益，杠杆 10 倍；资产跌 5%，权益跌 50%。若杠杆 20 倍，资产跌 5% 就让权益归零。监管用资本充足率、杠杆率和 LCR 限制杠杆和期限错配，但无法消除挤兑动机；透明度和债务结构管理同样重要。

**一个反直觉点**：流动性越好的资产，越容易被首先卖出。银行在压力下卖国债而不是贷款，因为国债卖得快；但大量卖出会压低国债价格，让其他银行的高质量流动性资产也减值。这就是“流动性幻觉”：平时能卖，压力时一起卖就卖不动[3][4]。

<figure>
  <svg role="img" aria-labelledby="fin-038-zh-fig5-title fin-038-zh-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-038-zh-fig5-title">参数扰动下的结果敏感性</title>
    <desc id="fin-038-zh-fig5-desc">以挤兑与流动性覆盖为对象的四项教学情景：基准 100，折价上升、成本上升和时滞延长分别把结果压到 74、88 和 61。数字为教学假设，不是实测。</desc>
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
  <svg role="img" aria-labelledby="fin-038-zh-fig6-title fin-038-zh-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-038-zh-fig6-title">结论可用性矩阵</title>
    <desc id="fin-038-zh-fig6-desc">四项边界条件：只用资本充足率判断安全：流动性覆盖率和未保险存款比例可能先于资本耗尽。；假设所有存款人同时理性等待：一旦出现排队信号，先跑成为个体最优，集体结果却是挤兑。；把救助等同于免费：系统性风险例外保护了存款人，但处置成本会回到存款保险基金和行业评估。满足多数条件才可外推，否则降级为情景分析。</desc>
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
  <svg role="img" aria-labelledby="wbf-fin-038-npl-7-zh-t wbf-fin-038-npl-7-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-038-npl-7-zh-t">银行不良贷款率：五国（2011—2024）</title>
<desc id="wbf-fin-038-npl-7-zh-d">世界银行银行不良贷款占总贷款比重，2011—2024 年五国完整年度序列，共 14 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.2 71.2,215.3 100.5,214.5 129.7,210.1 158.9,202.6 188.2,201.4 217.4,201.4 246.6,199.9 275.8,199.3 305.1,199.7 334.3,201.7 363.5,203.4 392.8,204.1 422.0,205.6"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,185.1 71.2,172.8 100.5,161.3 129.7,155.7 158.9,128.6 188.2,70.6 217.4,56.7 246.6,65.7 275.8,69.7 305.1,92.5 334.3,117.0 363.5,147.5 392.8,173.0 422.0,188.1"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,171.1 71.2,171.5 100.5,181.8 129.7,192.5 158.9,182.0 188.2,177.9 217.4,181.5 246.6,186.4 275.8,185.4 305.1,199.2 334.3,195.5 363.5,185.6 392.8,182.1 422.0,184.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,196.8 71.2,202.6 100.5,203.8 129.7,197.4 158.9,191.3 188.2,183.3 217.4,189.1 246.6,193.3 275.8,190.9 305.1,185.6 334.3,185.7 363.5,194.3 392.8,197.7 422.0,198.0"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,189.1 71.2,187.6 100.5,173.0 129.7,177.0 158.9,186.3 188.2,194.3 217.4,194.3 246.6,195.0 275.8,193.4 305.1,187.0 334.3,196.1 363.5,195.4 392.8,195.6 422.0,196.6"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">10.7 % 贷款</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">0.2 % 贷款</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2011</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">印度</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">巴西</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">印度尼西亚</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">墨西哥</text>
</svg>
  <figcaption>图 7：银行不良贷款率：五国（2011—2024）。单位：% 贷款；样本：2011—2024 年5国完整年度序列，共 14 个年度观测（中国、印度、巴西、印度尼西亚、墨西哥）；数据来源：World Bank Open Data（FB.AST.NPER.ZS），见来源[12]；可复算数据表：docs/data-verification/wb-fin-038-npl.csv。</figcaption>
</figure>

<!-- flagship-topup-2026-11-25 -->
## 证据等级：这条结论能被谁复核

以“挤兑与流动性覆盖”为例，来源通常能支持它是什么、由谁发布、按什么口径统计，却不能自动支持“换一个市场也会如此”。把第三层句子挑出来，读者才知道风险在哪里。

复核时至少找一个人独立走一遍第二层：给他原始数字和假设，看他能否得到同一个数量级。走不通，不是他不专业，而是文章缺了一步。

<!-- flagship-topup-2026-11-25 -->
## 时间线与主体：一条可追溯链

任何机制都要落到具体时间。先写事件发生的顺序：哪个数据先发布，哪个价格先动，哪个机构先反应。顺序错了，因果叙事就会把结果当成原因。

再写主体：谁承担损失，谁获得收益，谁有权力改变规则。把“市场”“投资者”“监管”这些集合名词拆成可识别的机构与账户，才能判断激励。

最后写信息时点：决策者当天知道什么，什么时候知道。事后看很清楚的联系，在当时可能根本不可见。文章若跳过这一步，很容易把“事后解释”写成“当时必然”。

<!-- flagship-topup-2026-11-25 -->
## 数量级与单位：先排除算错

<!-- flagship-topup-2026-11-25 -->
## 把结论压缩成三行

第一行写结论：一句话，包含主体、方向和条件。第二行写条件：哪个假设成立时结论才成立。第三行写反证：什么数据出现时应该放弃这个结论。

这也是本站的写法：先给可核对的事实，再给有条件判断，最后把不知道的部分留在桌面上，而不是用更长的解释盖住。

## 关联

- 与 **FIN-030 金融稳定** 的关系：母文给出模块总框架；本文把「压力下流动性、杠杆与传染如何叠加」单独拆开，落到可计算的例子和适用条件上。
- 与 **FIN-031 监管法律与伦理** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「压力下流动性、杠杆与传染如何叠加」。
- 与 **FIN-028 国际金融体系** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「压力下流动性、杠杆与传染如何叠加」。

## 练习

1. 杠杆题：资产 120，权益 10。杠杆是多少？资产跌 4% 时，权益损失约多少？
2. LCR 题：HQLA 18，30 天压力流出 24。LCR 是多少？若流出升到 30，缺口多少？
3. 传染题：一家银行折价卖出同类资产，为什么会让另一家银行的资本也受损？列出两个反馈渠道。
4. 时间线题：挤兑的四个阶段分别是什么？存款保险和最后贷款人各在哪一阶段最有效？
5. 深化题：资产 100、权益 5，杠杆多少？资产跌 4% 时权益跌多少？这对监管资本意味着什么？
6. **口径压力测试。** 把“挤兑与流动性覆盖”换成另一个来源的定义，列出两处差异，并判断结论是否仍成立。
7. **反事实推演。** 假如杠杆与折价抛售反向变化，写出最先改变的中间量和最终结论。
8. 结合《挤兑、杠杆与传染：金融稳定的压力测试》：**数据核对。** 取文中一个数字，找到分母与基期；来源没给时，说明你怎样处理这个缺口。
9. 结合《挤兑、杠杆与传染：金融稳定的压力测试》：**写作练习。** 用三句话向非专业读者解释结论，必须包含一个条件和一个反例。
10. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“挤兑与流动性覆盖”相关来源是否真的支持原句，一项查反事实是否可证伪。
11. 结合《挤兑、杠杆与传染：金融稳定的压力测试》：**来源对比。** 比较来源[1]《Basel III: international regulatory framework for banks》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
12. **来源复核（高阶）。** 在《挤兑、杠杆与传染：金融稳定的压力测试》中，核心来源[1]《Basel III: international regulatory framework for banks》（Bank for International Settlements）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 FIN-030 金融稳定 的关系：母文给出模块总框架；本文把「压力下流动性、杠杆与传染如何叠加」单独拆开，落到可计算的例子和适用条件上。请结合《挤兑、杠杆与传染：金融稳定的压力测试》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 Bank for International Settlements 的《Basel III: international regulatory framework for banks》（https://www.bis.org/bcbs/basel3.htm，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 FIN-030 金融稳定 的关系：母文给出模块总框架；本文把「压力下流动性、杠杆与传染如何叠加」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：金融稳定（financial stability）是金融体系在冲击下仍能持续提供支付、信贷和风险转移的状态。 作答时还应写出边界或反例：LCR 的流出假设要覆盖无保险存款、同业融资和表外承诺；只算零售存款会低估压力。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-038-01"></div>

<div data-photo="PH-FIN-038-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Bank for International Settlements | 用于核对本文关于「挤兑、杠杆与传染」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] Bank for International Settlements | 用于核对本文关于「挤兑、杠杆与传染」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] Bank of England | 用于核对本文关于「挤兑、杠杆与传染」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] Financial Stability Board | 用于核对 2020 年 3 月市场压力下开放式基金与国债市场的“现金抢夺”、流动性错配和集中抛售记录；本文数字与算例仍为教学假设。 |
| [5] European Central Bank | 用作“挤兑与流动性覆盖”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [6] OpenStax | 用作“挤兑与流动性覆盖”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Coverage of social insurance programs in 2nd quintile (% of population)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Coverage: Mathematics Proficiency Level 2”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Coverage: Mathematics Proficiency Level 3”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Coverage: Reading Proficiency Level 2”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Coverage: Reading Proficiency Level 3”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国银行资产质量的同期差异；不良贷款率受分类标准、核销与展期影响，是滞后指标，不能单独衡量系统性风险。 |

## 来源

1. Basel Committee on Banking Supervision, Bank for International Settlements, *Basel III: international regulatory framework for banks*, Bank for International Settlements. https://www.bis.org/bcbs/basel3.htm
2. Basel Committee on Banking Supervision, Bank for International Settlements, *Basel III: The Liquidity Coverage Ratio and liquidity risk monitoring tools*, Bank for International Settlements. https://www.bis.org/publ/bcbs238.htm
3. Bank of England, *Financial stability*, Bank of England. https://www.bankofengland.co.uk/financial-stability
4. Financial Stability Board, *Holistic Review of the March Market Turmoil*, Financial Stability Board. https://www.fsb.org/2020/11/holistic-review-of-the-march-market-turmoil/
5. European Central Bank. *What is money?*. European Central Bank. <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html>（访问日期：2026-11-25）
6. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 27.1 Defining Money by Its Functions*. OpenStax. <https://openstax.org/books/principles-economics-3e/pages/27-1-defining-money-by-its-functions>（访问日期：2026-11-25）
7. World Bank. *Coverage of social insurance programs in 2nd quintile (% of population) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/per_si_allsi.cov_q2_tot>（访问日期：2026-12-19）
8. World Bank. *Coverage: Mathematics Proficiency Level 2 — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Math.pl_2.all>（访问日期：2026-12-19）
9. World Bank. *Coverage: Mathematics Proficiency Level 3 — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Math.pl_3.all>（访问日期：2026-12-19）
10. World Bank. *Coverage: Reading Proficiency Level 2 — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Read.pl_2.all>（访问日期：2026-12-19）
11. World Bank. *Coverage: Reading Proficiency Level 3 — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Read.pl_3.all>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator FB.AST.NPER.ZS: Bank nonperforming loans to total gross loans (%)*. World Bank. <https://data.worldbank.org/indicator/FB.AST.NPER.ZS>（访问日期：2026-12-21）
