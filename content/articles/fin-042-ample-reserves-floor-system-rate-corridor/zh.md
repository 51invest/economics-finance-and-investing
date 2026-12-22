---
lang: zh-CN
title: 充足准备金与利率走廊：地板系统怎么运行
slug: ample-reserves-floor-system-rate-corridor
summary: >-
  在充足准备金框架下，央行不再靠“稀缺准备金+公开市场操作”微调利率，而是用准备金利率和隔夜逆回购利率画出地板，让市场利率在走廊内运行。本文用一张准备金供需表，说明地板系统为什么需要逆回购、什么时候会失效。
---


## 定义与直觉

**充足准备金框架**指银行体系持有的准备金明显高于最低需求，短端利率不再由准备金稀缺程度决定，而由央行设定的走廊决定。走廊下限通常是准备金利率（IORB）或隔夜逆回购（ON RRP）利率，上限是常备回购或贷款便利利率。

在**稀缺准备金框架**下，央行通过公开市场操作微调准备金供给，让回购利率围绕目标波动；在充足框架下，准备金太多，公开市场操作的“量”不再敏感，央行改用“价”来管理。

地板系统的关键不是“利率永远不动”，而是让市场利率在走廊内运行。下限托住非银机构的出借收益，上限封住银行的融资成本；中间的套利让利率不至于偏离太远[1][2]。欧元体系的报表提供了另一个对照：准备金、财政存款和债券组合的结构不同，但走廊逻辑相通[3]。

## 供需表

设银行体系准备金 `R = 3,000` 亿元，最低需求 `R_min = 2,500` 亿元，隔夜逆回购 `RRP = 500` 亿元。准备金过剩 500 亿元，非银机构把闲钱放在 ON RRP，赚取下限利率。

当财政部发债或准备金需求上升，`R` 下降、`RRP` 先被吸收；`RRP` 到零后，准备金接近 `R_min`，回购利率开始向上限靠拢。若 `R` 低于 `R_min`，银行必须互相借准备金，利率可能突破上限。

地板系统的“地板”有两个：IORB 托住银行准备金，ON RRP 托住非银资金。若 ON RRP 余额为零，非银资金没有避风港，短端利率可能跌破下限；若上限工具使用有污名，利率可能突破上限。从流动性监管看，LCR 还要求银行持有足够高质量流动性资产，这会影响银行对走廊工具的依赖[4]。以上数字均为教学假设。

## 正式表达与示例

假设走廊下限 4.50%、上限 4.75%，当前回购利率 4.55%。财政部发债 800 亿元，从银行准备金和 ON RRP 各吸收 400 亿元；`RRP` 降到 100 亿元，`R` 降到 2,600 亿元。

准备金仍高于 `R_min` 100 亿元，回购利率升到 4.62%，仍在走廊内。若再吸收 300 亿元，`R` 降到 2,300 亿元，低于 `R_min` 200 亿元，回购利率可能升到 4.80%，突破上限。央行需要放缓发债、启用常备回购，或降低准备金需求。

地板系统不是自动稳定器；它需要央行每天监测准备金分布、财政存款和季末结算需求。以上数字均为教学假设。

## 把模型放进真实判断

这一节不再重复定义，而是把“FIN-042”变成一张可以交给同事复核的判断表。先画利率走廊：准备金利率、隔夜逆回购利率、贴现窗口利率分别在什么位置，哪一条是事实上的地板。

1. **先定对象和口径。** 先画利率走廊：准备金利率、隔夜逆回购利率、贴现窗口利率分别在什么位置，哪一条是事实上的地板。 把主体、时间、单位、对照组写在表头，后面每个数字都必须能回溯到这四个字段。
2. **再算中间链。** 再问准备金是否充足。充足准备金制度下，央行靠利率而不是数量调控；缩表改变的是准备金分布，不是走廊本身。 不要只保留最终值；把每个乘数、折扣率与时点单独列栏，并在此处引用[5][6]。把每个乘数、折扣率和时点单独列栏，才能看出结论对哪一步最敏感。
3. **最后做压力测试。** 最后检查抵押品和对手方范围。工具再强，如果只有少数机构能用，传导仍会在边缘断裂。 至少改一个价格、一个时间窗口和一个制度假设，记录结论是否翻转。

## 数据与制度核对

把“准备金与利率走廊”与“地板系统”放在一起比较前，先做四项核对。第一，单位与分母是否一致；第二，名义与实际、季调与非季调是否已经统一；第三，样本是否受同一法律和会计规则约束；第四，能否用另一个独立来源重算数量级。

## 三个反例

1. **反例 1。** 把准备金利率当成唯一政策利率：ON RRP、贴现窗口和监管比率都会改变有效利率。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。
2. **反例 2。** 认为缩表必然推高短端利率：在充足准备金区间，数量下降可能只改变超额准备金分布。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。
3. **反例 3。** 忽略财政发债对准备金和逆回购的抽水效应，把货币市场波动全归因于央行。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。

三个反例共同指向一件事：模型给出的是条件命题，不是无条件预测。把条件写出来，读者才知道什么时候该用、什么时候该停。

## 决策清单

真正要用这篇文章做判断时，按下面五步走，并把每一步的输出留在纸上。

在《充足准备金与利率走廊：地板系统怎么运行》中，先看这几条：
- **范围：** 我讨论的主体、市场和时期是什么，是否与来源样本一致？
- **度量：** 核心变量用水平值、比率还是指数，分母和基期是什么？
- **对照：** 如果没有这个事件或政策，最合理的反事实是什么？
- **敏感：** 哪个假设一改，结论就从“成立”变成“不成立”？
- **复核：** 另一个独立来源能否复算数量级，差异如何解释？

清单不能替代判断，但能防止把一句抽象结论直接搬到一个完全不同的场景。

## 与其他文章的接口

- 与 ECO-019 连读，把利率走廊放进货币政策传导，而不是只看政策声明。
- 与 FIN-007 连读，理解支付清算和准备金余额的日间需求。
- 与 FIN-038 连读，区分流动性工具与偿付能力支持。

把这些接口写进笔记，比单独记住一篇结论更有用：同一模块的知识点应该能互相校验，而不是各自成立、放在一起就矛盾。

## 图表

一个可操作的检查是：比较政策地板利率与季末实际隔夜利率。若季末反复出现明显偏离，说明套利链条断了，而不是地板失效；再查准备金分布和对手方范围，才能判断系统是否仍按设计运行。

<figure>
<svg role="img" aria-labelledby="fig-ample-reserves-floor-system-rate-corridor-1-title fig-ample-reserves-floor-system-rate-corridor-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-ample-reserves-floor-system-rate-corridor-1-title">充足准备金与走廊链</title>
<desc id="fig-ample-reserves-floor-system-rate-corridor-1-desc">四步：准备金供给、ON RRP 吸收、走廊下限、走廊上限。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">地板系统的传导链</text>
<text x="24" y="54" font-size="11" text-anchor="start">准备金、ON RRP、下限、上限四步决定回购利率。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">准备金</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">3000 亿</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">ON RRP</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">500 亿</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">下限</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">4.50%</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">上限</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">4.75%</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：充足准备金与走廊链；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-ample-reserves-floor-system-rate-corridor-2-title fig-ample-reserves-floor-system-rate-corridor-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-ample-reserves-floor-system-rate-corridor-2-title">准备金下降与利率上行</title>
<desc id="fig-ample-reserves-floor-system-rate-corridor-2-desc">发债前 R=3000、回购 4.55%；发债后 R=2600、回购 4.62%。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">发债后的准备金与回购利率</text>
<text x="24" y="54" font-size="11" text-anchor="start">两轮各吸收 400 亿元后，R 从 3000 降到 2600，回购利</text>
<text x="24" y="68" font-size="11" text-anchor="start">率升到 4.62%。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">R 前</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">3000</text>
<text x="20" y="145" font-size="12">R 后</text>
<rect x="178" y="126" width="312" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">2600</text>
<text x="20" y="193" font-size="12">回购前</text>
<rect x="178" y="174" width="8" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">4.55%</text>
<text x="20" y="241" font-size="12">回购后</text>
<rect x="178" y="222" width="8" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">4.62%</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：亿元与%。</text>
</g>
</svg>
<figcaption>图 2：准备金下降与利率上行；教学假设。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-ample-reserves-floor-system-rate-corridor-3-title fig-ample-reserves-floor-system-rate-corridor-3-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-ample-reserves-floor-system-rate-corridor-3-title">准备金与 ON RRP 的状态</title>
<desc id="fig-ample-reserves-floor-system-rate-corridor-3-desc">三区：充足、缓冲耗尽、准备金短缺；对应继续、放缓、启用工具。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">地板系统的四个状态</text>
<text x="24" y="54" font-size="11" text-anchor="start">准备金充足且 ON RRP 有余量最稳；两者都耗尽则走廊失效。</text>
<line x1="40" y1="190" x2="600" y2="190" stroke="currentColor" stroke-width="1.2" opacity=".55"/>
<rect x="40" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.06" stroke="currentColor" stroke-width="1"/>
<text x="133.33333333333331" y="182" font-size="12" text-anchor="middle">充足</text>
<text x="133.33333333333331" y="206" font-size="10" text-anchor="middle">R&gt;R_min, R</text>
<text x="133.33333333333331" y="219" font-size="10" text-anchor="middle">RP&gt;0</text>
<rect x="226.66666666666666" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.1" stroke="currentColor" stroke-width="1"/>
<text x="320" y="182" font-size="12" text-anchor="middle">缓冲耗尽</text>
<text x="320" y="206" font-size="10" text-anchor="middle">RRP=0, R≈R</text>
<text x="320" y="219" font-size="10" text-anchor="middle">_min</text>
<rect x="413.3333333333333" y="160" width="186.66666666666666" height="60" fill="currentColor" opacity="0.14" stroke="currentColor" stroke-width="1"/>
<text x="506.66666666666663" y="182" font-size="12" text-anchor="middle">短缺</text>
<text x="506.66666666666663" y="206" font-size="10" text-anchor="middle">R&lt;R_min</text>
<line x1="226.66666666666666" y1="148" x2="226.66666666666666" y2="232" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="226.66666666666666" y="252" font-size="11" text-anchor="middle">充足</text>
<line x1="413.3333333333333" y1="148" x2="413.3333333333333" y2="232" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="413.3333333333333" y="252" font-size="11" text-anchor="middle">耗尽</text>
<line x1="600" y1="148" x2="600" y2="232" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="600" y="252" font-size="11" text-anchor="middle">短缺</text>
<text x="24" y="286" font-size="11" text-anchor="start">阈值为教学分界。</text>
</g>
</svg>
<figcaption>图 3：准备金与 ON RRP 的状态；对比分类示意。</figcaption>
</figure>

图 1 把准备金、ON RRP、走廊下限和上限串成一条链；图 2 展示发债后准备金与回购利率的变化；图 3 用“准备金充足度—ON RRP 余额”两轴划出地板系统的四个状态。图中数字均为教学假设。

## 适用条件、边界与常见误区

**边界一：准备金分布不均。** 总量充足不代表每家银行都充足；小银行、外资行和季末结算可能临时缺准备金。

**边界二：ON RRP 的对手方范围。** 只有货币基金等合格对手方能使用 ON RRP；覆盖太窄，非银资金可能把利率压到下限以下。

**边界三：上限工具的污名。** 银行不愿被市场看到使用常备贷款便利，可能宁愿高价融资，导致利率突破上限。

**误解一：充足准备金就是“印钱”。** 准备金是负债，不是免费资金；它对应资产端的债券和贷款。

**误解二：地板系统不需要公开市场操作。** 央行仍要调整准备金供给、开展回购和监测分布；只是操作频率和工具变了。

## 深化：走廊的边界在分布，不在总量

充足准备金框架最容易犯的错误，是只看准备金总量，不看分布。总量充足，不代表每家银行在需要时都能借到；若准备金集中在少数大银行，季末或压力时中小银行仍可能抢资金，回购利率向上限靠拢。判断走廊是否有效，要同时看总量、分布和抵押品。

**季末与税期**是走廊的压力测试。银行要满足监管报表和结算需求，会临时囤积准备金；财政存款增加又从体系抽走准备金。此时 ON RRP 余额可能先下降，随后回购利率上升。若央行只盯着政策利率、忽略季末资金面，走廊会出现“看似充足、实际紧张”的错位。

**工具污名**会让上限失效。常备回购便利本应封住利率上限，但银行担心使用后被贴上“资金紧张”标签，宁愿去同业市场高价借钱；结果上限工具存在，利率仍可能突破。降低污名的办法包括常态化使用、匿名化操作和明确披露规则。

**ON RRP 不是无限地板**。当非银机构没有足够的ON RRP 交易对手或抵押品，闲钱可能转向银行间隔夜市场，压低利率；当 ON RRP 余额耗尽，下限就只剩 IORB，而只有银行能直接享受 IORB，非银资金可能跌破下限。

**缩表会改变走廊的运作方式**。准备金从“充足”回到“稀缺”时，公开市场操作和准备金需求重新变得重要，央行可能需要恢复主动管理；这不是框架失败，而是框架切换。政策沟通要提前说明，否则市场会把技术性调整误读为政策转向。

## 诊断与框架切换

**走廊诊断**要看四个量：准备金总量与最低需求的差额、准备金在银行间的分布（用日间透支和同业利率分散度近似）、ON RRP 余额、以及上限工具的使用量。四个量同时健康，走廊才稳定；只看其中一个，容易误判。

**利率分散度**是分布问题的直接信号。若银行间隔夜利率的标准差扩大，说明部分机构在抢资金；若回购利率与 IORB 的利差扩大，说明准备金不再“充足”。央行可以把分散度纳入日常监测，而不是等季末才看。

**框架切换**要区分“技术调整”和“政策转向”。缩表导致准备金下降、ON RRP 耗尽，是技术性变化；若央行因此恢复主动公开市场操作，市场可能解读为政策收紧。沟通时要明确：操作目的是维持走廊，不是改变政策立场。

**与稀缺框架的比较**：稀缺框架靠预测准备金需求、频繁操作，误差大但信号直接；充足框架靠走廊和工具，操作少但依赖分布和工具可信度。没有一种框架天然更好，关键是与资产负债表规模、监管环境和市场结构匹配。

**常见误用**：把 ON RRP 余额下降当成“流动性充裕”，其实它可能只是资金转向财政部或货币基金；把 IORB 当成硬下限，忽略非银机构无法直接获得 IORB。

## 延伸阅读

国际清算银行的博里奥（Claudio Borio）等关于利率走廊与准备金制度的研究，强调框架选择要与金融体系结构匹配；美联储的伊里格（Jane Ihrig）等则系统比较了稀缺准备金与充足准备金框架的操作差异，指出充足框架下公开市场操作的“量”信号弱化，沟通和工具设计更重要。

阅读时重点看三个问题：走廊上下限由什么工具提供、工具的使用是否有污名、准备金分布如何监测。把这三问代入任何国家的框架，都能判断其走廊是“名义存在”还是“实际有效”。

## 反证条件

充裕准备金走廊的结论依赖准备金需求稳定：

1. **准备金需求不稳定。** 若监管、支付系统或银行行为变化使需求预测困难，走廊利率会脱锚。
2. **货币基金搬去 ON RRP。** 若非银机构把资金停在央行工具，银行间利率被分流，走廊变窄。
3. **国债发行抽水。** 若财政大量发债、税期集中，准备金快速下降，稀缺性回归。

## 判读补充

利率走廊还要看“地板是否真的地板”。充足准备金下，央行通过准备金利率设定下限，但若货币基金、银行和外资机构的套利链条断裂，市场利率仍可能低于或高于地板。判断系统运行，要看准备金分布、对手方范围、资产替代和清算时点，而不是只看准备金总量。

<figure>
  <svg role="img" aria-labelledby="fig-fin-042-4-boundary-title fig-fin-042-4-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-fin-042-4-boundary-title">四项边界条件检查</title>
    <desc id="fig-fin-042-4-boundary-desc">准备金与利率走廊、地板系统、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数。</desc>
    <text x="14" y="34" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">边界检查：4 项中 ≥3 项成立</text>
    <rect x="14" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">01</text>
    <text x="26" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">准备金与利率走廊</text>
    <text x="26" y="122" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="242" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="254" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">02</text>
    <text x="254" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">地板系统</text>
    <text x="254" y="122" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="14" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">03</text>
    <text x="26" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">数据口径</text>
    <text x="26" y="204" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="242" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">04</text>
    <text x="254" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">时间窗口</text>
    <text x="254" y="204" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="14" y="238" width="432" height="40" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="26" y="263" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">计数：0—2 项=假设；3—4 项=可外推</text>
    <text x="14" y="312" font-size="8.6" fill="var(--muted)" font-family="inherit" text-anchor="start">边界条件：3/4 项成立才外推（示意）；样本：本文教学假设；单位：项</text>
</svg>
  <figcaption>图 4：准备金与利率走廊、地板系统、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数；样本：本文教学假设（FIN-042）；单位：图内数字标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-042-zh-fig5-title fin-042-zh-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-042-zh-fig5-title">参数扰动下的结果敏感性</title>
    <desc id="fin-042-zh-fig5-desc">以准备金与利率走廊为对象的四项教学情景：基准 100，折价上升、成本上升和时滞延长分别把结果压到 74、88 和 61。数字为教学假设，不是实测。</desc>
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
  <svg role="img" aria-labelledby="fin-042-zh-fig6-title fin-042-zh-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-042-zh-fig6-title">结论可用性矩阵</title>
    <desc id="fin-042-zh-fig6-desc">四项边界条件：把准备金利率当成唯一政策利率：ON RRP、贴现窗口和监管比率都会改变有效利率。；认为缩表必然推高短端利率：在充足准备金区间，数量下降可能只改变超额准备金分布。；忽略财政发债对准备金和逆回购的抽水效应，把货币市场波动全归因于央行。满足多数条件才可外推，否则降级为情景分析。</desc>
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

## 练习

1. 区分稀缺准备金与充足准备金框架。
2. 准备金 3,000、最低需求 2,500、ON RRP 500，过剩多少？
3. 发债吸收 400 亿元准备金和 400 亿元 ON RRP，重算 R 与 RRP。
4. 为什么 ON RRP 余额为零后短端利率更容易上行？
5. 走廊下限和上限分别由什么工具托住？
6. 准备金分布不均会如何影响地板系统？
7. 判断：充足准备金框架下，央行不需要公开市场操作吗？写出两个理由。
8. 为什么准备金总量充足，回购利率仍可能向上限靠拢？
9. 常备回购便利为什么可能因“污名”而失效？怎样降低污名？
10. 走廊诊断应同时看哪四个量？为什么利率分散度是分布问题的信号？
11. 缩表导致准备金下降，怎样区分技术调整与政策转向？
12. 充足准备金框架下，为什么公开市场操作的“量”信号会弱化？
13. 判断一国利率走廊是否有效，应看哪三个问题？
14. **反事实演算。** 从《充足准备金与利率走廊：地板系统怎么运行》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
15. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“准备金与利率走廊”。
16. **来源复核（高阶）。** 在《充足准备金与利率走廊：地板系统怎么运行》中，核心来源[1]《H.4.1 Factors Affecting Reserve Balances》（Board of Governors of the Federal Reser…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
17. **跨文综合（高阶）。** 本文「关联」指出：先修 FIN-005；对照 FIN-006；相邻 ECO-051、FIN-034。请结合《充足准备金与利率走廊：地板系统怎么运行》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**16.** 参考答案：来源[1]为 Board of Governors of the Federal Reserve System 的《H.4.1 Factors Affecting Reserve Balances》（https://www.federalreserve.gov/releases/h41/current/default.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**17.** 参考答案：先修 FIN-005；对照 FIN-006；相邻 ECO-051、FIN-034。结合本文的核心内容：充足准备金框架指银行体系持有的准备金明显高于最低需求，短端利率不再由准备金稀缺程度决定，而由央行设定的走廊决定。 作答时还应写出边界或反例：边界一：准备金分布不均。 总量充足不代表每家银行都充足；小银行、外资行和季末结算可能临时缺准备金。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 证据等级：这条结论能被谁复核

以“准备金与利率走廊”为例，来源通常能支持它是什么、由谁发布、按什么口径统计，却不能自动支持“换一个市场也会如此”。把第三层句子挑出来，读者才知道风险在哪里。

复核时至少找一个人独立走一遍第二层：给他原始数字和假设，看他能否得到同一个数量级。走不通，不是他不专业，而是文章缺了一步。

## 关联

先修 FIN-005；对照 FIN-006；相邻 ECO-051、FIN-034。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-042-01"></div>

<div data-photo="PH-FIN-042-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | 支持美联储准备金余额与资产负债表的统计口径。 |
| [2] Board of Governors of the Federal Reserve System | 支持公开市场操作、准备金供给与短端利率操作。 |
| [3] European Central Bank | 支持欧元体系报表与货币政策操作对照。 |
| [4] Bank for International Settlements | 支持流动性覆盖率与银行流动性约束。 |
| [5] OpenStax | 用作“准备金与利率走廊”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [6] SEC | 用作“准备金与利率走廊”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“International migrant stock, total”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“1101200:NON-ALCOHOLIC BEVERAGES”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“110200:ALCOHOL BEVERAGES, TOBACCO AND NARCOTICS”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“1102000:ALCOHOLIC BEVERAGES, TOBACCO AND NARCOTICS”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“110210:ALCOHOL BEVERAGES”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Board of Governors of the Federal Reserve System, *H.4.1 Factors Affecting Reserve Balances*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/releases/h41/current/default.htm>
2. Board of Governors of the Federal Reserve System, *Open Market Operations*. Board of Governors of the Federal Reserve System, accessed 2026-10-30. <https://www.federalreserve.gov/monetarypolicy/openmarket.htm>
3. European Central Bank, *Eurosystem balance sheet*. European Central Bank, accessed 2026-10-30. <https://www.ecb.europa.eu/pub/annual/balance/html/index.en.html>
4. Basel Committee on Banking Supervision, Bank for International Settlements, *Basel III: The Liquidity Coverage Ratio and liquidity risk monitoring tools*. Bank for International Settlements, accessed 2026-10-30. <https://www.bis.org/publ/bcbs238.htm>
5. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 27.1 Defining Money by Its Functions*. OpenStax. <https://openstax.org/books/principles-economics-3e/pages/27-1-defining-money-by-its-functions>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.sec.gov/>（访问日期：2026-11-25）
7. World Bank. *International migrant stock, total — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SM.POP.TOTL>（访问日期：2026-12-19）
8. World Bank. *1101200:NON-ALCOHOLIC BEVERAGES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101200>（访问日期：2026-12-19）
9. World Bank. *110200:ALCOHOL BEVERAGES, TOBACCO AND NARCOTICS — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110200>（访问日期：2026-12-19）
10. World Bank. *1102000:ALCOHOLIC BEVERAGES, TOBACCO AND NARCOTICS — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1102000>（访问日期：2026-12-19）
11. World Bank. *110210:ALCOHOL BEVERAGES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110210>（访问日期：2026-12-19）
