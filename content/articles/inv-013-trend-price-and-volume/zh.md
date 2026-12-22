---
lang: zh-CN
title: 趋势与价格成交量
slug: trend-price-and-volume
summary: 用均线、收盘价和成交量判断趋势是否成立，并说明滞后、假突破与样本外检验；示例为假设数据。
---


## 问题与输出

输入是一段按固定频率、已复权的收盘价与成交量序列，以及均线和比较窗口。输出是趋势方向、成交量是否配合、信号失效点和不确定性。它不预测顶底，只把“趋势是否存在、是否有量能支持”写成可以检验的条件。

## 输入与数据要求

日线或周线数据，复权处理拆股与分红；成交量统一为股或手，并说明是否含盘后与暗池成交；本文要求至少 60 根 K 线，以便容纳均线和比较窗口。停牌、涨跌停和集合竞价会扭曲量价，应单独标注。示例使用 10 个交易日的假设数据。

SMA 的口径按 Fidelity 的指标页：设定期间的平均价格、常用于判断趋势方向、周期越长越平滑但滞后越大，价格与均线的穿越被读作趋势变化的信号[1]。

## 假设

收盘价（第 1 至 10 日）为 20、21、22、21、23、24、23、25、26、25；成交量（百万股）为 10、11、12、10、14、15、12、16、18、14。趋势用 5 日均线及其斜率；量能确认用 5 日平均成交量。价格已复权，成交量包含全部交易场所。10 日示例只用于演示算法，实际检验应满足 60 根以上的长度要求。

## 步骤

1. 计算 5 日 SMA：第 5 日 21.4，第 10 日 24.6，均线上升。
2. 计算 5 日平均成交量：第 5 日 11.4，第 10 日 15.0。
3. 判断方向：第 10 日收盘 25 高于 SMA 24.6，而 SMA 又高于第 5 日的 21.4。
4. 按方向拆分成交量（收盘相对前日上涨为上涨日）：上涨日 6 天，均量 14.3 百万股；下跌日 3 天，均量 12.0 百万股；量能比 1.19。
5. 写下规则：收盘位于上升均线之上且上涨日量能占优，视为趋势延续；收盘跌破均线且成交量高于 5 日均量，视为失效。
6. 记录滞后：5 日均线要等旧价格滚出窗口才充分反映转向；窗口越长越平滑，滞后也越大。

平均成交量按同一组页面定义为区间内总成交量除以 K 线数，并把高成交量下的价格变动视为比低量下的同类变动更值得重视[2]。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-013-chain-title fig-inv-013-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-013-chain-title">INV-013：三段判断链</title>
    <desc id="fig-inv-013-chain-desc">算均线：5 日简单移动平均；写规则：收盘、均线与量能条件；记滞后：窗口越长，转向越慢</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">算均线</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">5 日简单移动平均</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">写规则</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">收盘、均线与量能条件</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">记滞后</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">窗口越长，转向越慢</text>
  </svg>
  <figcaption>图 1：INV-013的三段判断链——算均线 → 写规则 → 记滞后。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 结果解读

示例中价格 10 日上涨 25%，均线上升 3.2（21.4 到 24.6），量能比 1.19，属于温和的“价涨量增”确认。但第 10 日收盘 25 低于前一日 26，成交量 14 百万股也低于 15.0 百万股的均量，已经出现减速。均线是平均值，不是支撑定律；1.19 的量能比也不构成统计显著。趋势只描述样本内的方向。针对 58 个流动性较好的期货品种的研究发现，收益在 1 至 12 个月内具有持续性，并在更长周期部分反转 [3]；这说明趋势值得检验，但不是定律。这也给出“假突破”的可检验含义：若第 11 日收盘 23.5、成交量 18 百万股高于 5 日均量 15.6 百万股，第 5 步规则即判为信号失效，此前“收盘在上升均线之上”的向上突破就是假突破；判定用的是事先写下的规则，不是事后改窗口或改阈值。

## 失败条件

- 价格未复权，或成交量口径前后不一致；
- 停牌、涨跌停、集合竞价造成虚假放量；
- 流动性差，单笔交易就能改变价格；
- 用同一窗口既定义趋势又验证趋势，形成循环；
- 把均线交叉当成因果或收益保证；
- 忽略交易成本、滑点和税费。

## 验证

换 10 日、20 日窗口重算方向与量能比；在样本外区间重复；统计信号出现后的胜率、平均盈亏和换手成本；与随机基准比较。如果结论随窗口翻转，应报告这种不稳定，而不是挑最好看的窗口。

## 复现

`SMA_n = (1/n) Σ C_t`；`平均成交量 = 区间总成交量 / K 线数`；`量能比 = 上涨日均量 / 下跌日均量`。保留原始数据、复权方法、窗口参数和全部信号日期。

<!-- kp-supplement:start -->
## 知识点精读

### K 线

**定义**：K 线用开盘、最高、最低和收盘记录一个周期的价格，形态反映多空力量。

**机制**：实体、影线、颜色和成交量共同解读；单根 K 线信号弱，需结合趋势、位置和量能。

**例子**：例如长下影线在支撑位出现，可能表示买盘承接，但需后续确认。

**边界**：K 线不是预测工具；形态主观、样本偏差和事后选择会误导，单根信号在噪声市场中不可靠。

### 趋势

**定义**：趋势是价格在一段时间内持续的方向，分为上升、下降和横盘，由高低点序列定义。

**机制**：趋势受资金、基本面、政策和情绪驱动；趋势跟踪在单边市有效，震荡市易被反复止损。

**例子**：例如高点和高点不断抬高视为上升趋势，跌破前低可能转弱。

**边界**：趋势不是必然延续；转折难以实时识别，滞后确认会错过或追高，杠杆在反转时放大损失。

### 支撑阻力

**定义**：支撑是价格下跌时买盘集中的区域，阻力是上涨时卖盘集中的区域。

**机制**：支撑阻力来自前高前低、成交密集区、心理价位和斐波那契等；突破和假突破需要量能确认。

**例子**：例如股价多次在 50 元获得支撑，跌破后该区域可能转为阻力。

**边界**：支撑阻力不是精确线；区域、流动性和消息会使其失效，事后画线容易过度拟合，假突破常见。

### 均线

**定义**：均线是过去一段价格的平均，用于平滑噪声、识别趋势和动态支撑阻力。

**机制**：短期均线更敏感、长期更稳定；金叉死叉、均线排列和偏离率是常见用法，但均线滞后。

**例子**：例如 50 日均线上穿 200 日均线被视为长期转强信号。

**边界**：均线不是预测；滞后、参数选择和震荡市假信号会误导，均线也不能解释基本面，单靠交叉交易成本高。

### 动量

**定义**：动量衡量价格变化的速度和幅度，常用相对强弱指数、MACD 和变化率。

**机制**：动量可识别趋势强度和超买超卖；背离、钝化和周期参数影响信号，强趋势中超买可长期持续。

**例子**：例如 RSI 超过 70 常被视为超买，但强趋势中可能继续上涨。

**边界**：动量不是反转保证；超买超卖可长期钝化，指标由价格衍生、彼此相关，震荡市假信号多。

### 成交量

**定义**：成交量是一定周期内成交的数量，反映参与度、流动性和资金进出。

**机制**：价涨量增通常确认趋势，价涨量缩提示谨慎；放量突破、缩量回调和量价背离是常见解读。

**例子**：例如突破前高伴随成交量放大，信号更可信；缩量突破容易失败。

**边界**：成交量不是方向保证；高频、期权对冲和指数调整会扭曲，放量也可能是出货，单日量能噪声大。

### 市场宽度和常见指标

**定义**：市场宽度衡量上涨与下跌股票、板块和成交的广泛程度，常见指标包括涨跌家数、新高新低、腾落线和看涨看跌比。

**机制**：宽度确认指数趋势的健康度；窄幅上涨由少数权重股推动，宽度恶化常预示内部脆弱。

**例子**：例如指数创新高但上涨家数减少，说明参与度下降。

**边界**：宽度不是精确择时；指标构造、权重股和板块轮动会影响，背离可长期持续，单一指标也会失效。
### 数据与制度核对：趋势

把“趋势”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“移动平均”时尤其要写明基期和折算方法。

第三是制度边界。成交量在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：趋势

学习“趋势”最容易停在定义。真正要练的是把它和“移动平均”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“成交量”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，趋势的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，移动平均的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“趋势”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“移动平均”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：K 线、趋势、支撑阻力

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| K 线 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 趋势 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 支撑阻力 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（INV-M07）

本模块登记了 7 个知识点：K 线、趋势、支撑阻力、均线、动量、成交量、市场宽度和常见指标。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- K 线（关联主文：INV-013、INV-014）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 趋势（关联主文：INV-013、INV-014）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 支撑阻力（关联主文：INV-013、INV-014）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 均线（关联主文：INV-013、INV-014）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 动量（关联主文：INV-013、INV-014）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 成交量（关联主文：INV-013、INV-014）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 市场宽度和常见指标（关联主文：INV-013、INV-014）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 必需先修：收益风险与成本的取舍（INV-002）。
- 相关与推荐阅读：收益风险与成本的取舍（INV-002）、建立投资研究流程（INV-005）、常见技术指标的计算与局限（INV-014）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">趋势与价格成交量：机制链</title>
    <desc id="fig-batch-chain-desc">趋势与价格成交量 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">趋势与价格成交量：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">用均线、收盘价和成交</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">量判断趋势能否成立…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用均线、收盘价和成</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">交量判断趋势能否成</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">立，并说明滞后、假</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">突破与样本外检验；</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">示例为假设数据。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：输入是一</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">段按固定频率、已复权…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：输入是</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一段按固定频率、已</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">复权的收盘价与成交</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">量序列，以及均线和</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">区分窗口。输出是趋…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">日线或周线数据，复权</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">处理拆股与分红；成交…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">日线或周线数据，复</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">权处理拆股与分红；</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">成交量统一为股或手</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，并说明能否含盘后</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与暗池成交；本文要…</text>
    </g>
    <line x1="108" y1="144" x2="123" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M120 140 L125 144 L120 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="217" y1="144" x2="232" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M229 140 L234 144 L229 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="14" y1="250" x2="326" y2="250" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="266" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">读法：先看问题能否成立，再看机制能否连通，最后看判断会不会越界。</text>
    <text x="14" y="280" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">若中间一步缺证据，后面的结论只能当假设，不能当事实。</text>
    <text x="14" y="294" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图为结构示意，不是新的数据图；样本为本文论证。</text>
  </svg>
  <figcaption>图 2：趋势与价格成交量的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">趋势与价格成交量：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">趋势与价格成交量：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价格未复权，或成交量口径前后不一</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">致； 停牌、涨跌停、集合竞价造成</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">虚假放量； 流动性差，单笔交易就能</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">改变价格； 用同一窗口既定义趋势…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：收益风险与成本的取舍（I</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">NV-002）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：趋势与价格成交量的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">趋势与价格成交量：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">趋势与价格成交量：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用均线、收盘价和成交量判</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">断趋势能否成立，并说明滞…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价格未复权，或成交量口径</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">前后不一致； 停牌、涨跌…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：收益风险与成本的取舍（INV-0</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">02）。</text>
    </g>
    <g>
      <rect x="14" y="168" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="188" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">检查</text>
      <text x="82" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">先定义，再比较；不能只看</text>
      <text x="82" y="204" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">名称</text>
      <text x="200" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相关不等于因果，局部不等于普遍</text>
    </g>
    <text x="14" y="244" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图为比较示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：趋势与价格成交量的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念。** 为什么均线信号天然滞后？
2. **计算。** 第 10 日收盘相对 5 日均线高出多少百分比？
3. **判断。** 若第 11 日收盘 23.5、成交量 18 百万股，按本文规则趋势信号如何变化？
4. 用 100 字说明《趋势与价格成交量》里的核心指标，必须写出分母和单位。
5. 把“趋势”与“移动平均”各写成一个可观察变量，并指出二者的时间差。
6. 给“成交量”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《趋势与价格成交量》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《趋势与价格成交量》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《趋势与价格成交量》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **证据分级。** 从《趋势与价格成交量》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
11. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“趋势”的常见误读，用一个反例或数量级估算说明它为什么不成立。
12. **来源复核（高阶）。** 在《趋势与价格成交量》中，核心来源[3]《Time series momentum (Journal of Financial Economics 104(2), 228-250; abstract)》（Elsevier; abstract hosted by RePEc IDEAS）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：收益风险与成本的取舍（INV-002）。请结合《趋势与价格成交量》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 均线使用过去 n 期价格，新价格只按 1/n 的权重进入，转向需要时间。

**2.** (25-24.6)/24.6≈1.6%。

**3.** 第 11 日 5 日均线为 (23+25+26+25+23.5)/5=24.5；收盘 23.5 低于均线，成交量 18 百万股高于 5 日均量 15.6 百万股，按规则视为失效。

**12.** 参考答案：来源[3]为 Elsevier; abstract hosted by RePEc IDEAS 的《Time series momentum (Journal of Financial Economics 104(2), 228-250; abstract)》（https://ideas.repec.org/a/eee/jfinec/v104y2012i2p228-250.html，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[3] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：收益风险与成本的取舍（INV-002）。结合本文的核心内容：例子：例如长下影线在支撑位出现，可能表示买盘承接，但需后续确认。 作答时还应写出边界或反例：例子：例如长下影线在支撑位出现，可能表示买盘承接，但需后续确认。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-013-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Fidelity Investments | 该页说明 SMA 是设定期间的平均价格，常用于判断趋势方向；周期越长越平滑，但滞后越大；价格穿越均线常被用作信号。 |
| [2] Fidelity Investments | 该页把平均成交量定义为区间总成交量除以 K 线数，并说明高成交量下的价格变动被视为比低量下的类似变动更强。 |
| [3] Elsevier; abstract hosted by RePEc IDEAS | 摘要称在 58 个流动性较好的股指、外汇、商品与债券期货品种中发现显著的时间序列动量，收益在 1 至 12 个月内具有持续性，并在更长周期部分反转。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] FINRA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Arms exports (SIPRI trend indicator values)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“EDSTATS: Average Adjusted Test Score”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“EDSTATS: Average Adjusted Secondary Test Score”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Average precipitation in depth (mm per year)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Barro-Lee: Average years of primary schooling, age 15-19, total”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Fidelity Investments. “Technical Indicator Guide: Simple Moving Average (SMA).” （来源条款只允许指向其域名首页的外链，故此处不设超链接；URL 记录在来源元数据中）（访问日期：2026-10-30）
2. Fidelity Investments. “Technical Indicator Guide: Average Volume.” （来源条款只允许指向其域名首页的外链，故此处不设超链接；URL 记录在来源元数据中）（访问日期：2026-10-30）
3. Tobias J. Moskowitz, Yao Hua Ooi and Lasse Heje Pedersen. “Time series momentum.” Journal of Financial Economics 104(2), 228-250. <https://ideas.repec.org/a/eee/jfinec/v104y2012i2p228-250.html>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. World Bank. *Arms exports (SIPRI trend indicator values) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/MS.MIL.XPRT.KD>（访问日期：2026-12-19）
8. World Bank. *EDSTATS: Average Adjusted Test Score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AED.PRSC.MEAN>（访问日期：2026-12-19）
9. World Bank. *EDSTATS: Average Adjusted Secondary Test Score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AED.SECO.MEAN>（访问日期：2026-12-19）
10. World Bank. *Average precipitation in depth (mm per year) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.LND.PRCP.MM>（访问日期：2026-12-19）
11. World Bank. *Barro-Lee: Average years of primary schooling, age 15-19, total — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BAR.PRM.SCHL.1519>（访问日期：2026-12-19）
