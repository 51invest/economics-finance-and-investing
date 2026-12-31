---
lang: zh-CN
title: 数据单位与统计口径
slug: data-units-and-definitions
summary: 同名指标可能有不同分母、单位、频率和季调口径；比较前先确认定义，缺失值不能填成零。
---


## 研究问题

两个都叫“失业率”或“通胀”的数字，为什么可能不能直接比较？数据不是脱离定义的纯数字。单位、分母、频率、季调、修订、地理范围和价格基期都会改变含义。本文给出一套比较前的检查清单，并用失业率、价格指数、GDP 与债务说明常见错误。

## 数据与定义

### 单位与分母

- **水平**：人数、金额、指数点；
- **比率**：失业率、利率、增长率，必须说明分母；
- **指数**：以某基期为 100，水平本身没有直接经济单位；
- **存量**：某一时点的余额，如债务、资产；
- **流量**：一段期间的发生额，如 GDP、收入、投资。

假设失业人数为 850 万，劳动力为 1.70 亿，失业率为 `850 万 / 1.70 亿 = 5.0%`。这个 5% 是劳动力中的比例，不是总人口中的比例。若总人口为 3.4 亿，拿 850 万除以总人口会得到约 2.5%，但那是另一个指标，不能称为失业率。

价格指数从 120 上升到 125，涨幅是 `125 / 120 - 1 ≈ 4.17%`，不是 5 个百分点，也不是 5%。指数水平 125 与 120 的差是 5 个指数点；只有把指数换算成增长率，才能说价格上涨约 4.17%。

GDP 是年度或季度流量，政府债务是时点存量。说“今年债务增加了 2 万亿（本例假设为美元，且是年度流量）”时，要区分当年新增借款（流量）和债务余额（存量）；用债务余额除以 GDP 得到的比值，中文里“债务率”一词在不同口径下也指外债与出口之比，因此更稳妥的写法是直接说明“政府债务余额占 GDP 比重”，并给出分子分母的期间和口径。

变量、总体与样本的口径取自 OpenStax：数据是变量的取值，总体是研究对象的集合，样本是总体的子集，变量分为定性（分类）与定量（数值）两类[1]。

## 频率、季调与修订

- **频率**：月度、季度、年度不能随意混用；把季度值插值成月度值不会创造新信息。
- **季调**：季调序列去除日历和季节规律，便于观察趋势；未季调序列保留季节波动。两者不能混用，也不能把季调后的月度变化直接当成年度同比。
- **修订**：初次发布值可能随后修订；研究应记录数据版本、取得时间和发布日期。用最新修订值做历史回测，可能引入前视偏差。
- **缺失与零**：缺失表示未知，不能填零；零可能是真实观测。缺失值、停发、未披露和真实零要分开记录。
- **名义与实际**：名义值未扣除物价变化；实际值使用价格指数或平减指数。名义工资上涨 5%、CPI 上涨 3%，实际工资约上涨 `1.05 / 1.03 - 1 ≈ 1.94%`，不是 2 个百分点。
- **汇率方向**：`USD/JPY` 表示每美元多少日元，`JPY/USD` 表示每日元多少美元，两者互为倒数。转换时必须注明报价方向、日期和汇率来源。
- **地理与制度**：国家边界、统计覆盖、季调方法和指标定义会变化；跨国比较不能只看指标名称。

ONS 原文说明的是：季调的目的在于去除与年内时点相关的系统性日历变异（即季节效应），以便在相邻期间之间作比较[3]（逐字原文见来源 3 的登记）。至于“季调序列与未季调序列不能直接混用”，这是本站的写作口径——本站术语表条目 TERM-SEASONAL-ADJUSTMENT（季节调整／seasonal adjustment，释义明写“去除规律性季节和日历效应；季调与未季调不能混用。”），属本站立场，不是 ONS 的句子；把季调后的月度变化直接当年度同比同样属于口径混用，本文按本站规则提出。

## 例子与计算

本篇的四个算式（数值为教学假设，按本文口径直接计算）：失业率取劳动力为分母 `8.5 ÷ 170 = 5.0%`，若误用人口 `8.5 ÷ 340 = 2.5%` 已换成另一个指标；指数点不是百分数，CPI 从 120 升到 125 的涨幅是 `125 ÷ 120 − 1 = 4.17%`，不是 5 个百分点；季调后月度指数由 1.03 升到 1.05，月环比为 `1.05 ÷ 1.03 − 1 = 1.94%`；把月度 0.3% 简单年化得 `0.3% × 12 = 3.6%`，按复利则为 `(1.003)^12 − 1 = 3.66%`，两式都成立但口径不同，正文不得只挑一个说法。以上为本文计算，不取自任何登记来源。

| 说法 | 问题 | 正确表述 |
| --- | --- | --- |
| “失业率 5%，所以 5% 的总人口失业” | 分母错 | 失业人数占劳动力的 5% |
| “CPI 从 120 到 125，通胀 5%” | 把指数点当百分比 | 涨幅约 4.17% |
| “债务今年增加 2 万亿” | 存量与流量混淆 | 明确是余额变化还是当年新增借款 |
| “季调后上升 0.3%，所以全年上升 3.6%” | 把月度变化简单年化 | 说明季调口径，使用同比或明确年化方法 |
| “缺失值按 0 处理” | 把未知当真实值 | 保留缺失并说明处理规则 |

<figure>
  <svg role="img" aria-labelledby="fig-unit-title fig-unit-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-unit-title">指数点差不等于百分比涨幅</title>
    <desc id="fig-unit-desc">两根零基线柱，每百分点二十四像素。左柱为把 CPI 从一百二十升到一百二十五直接读成百分之五的错误口径，高一百二十像素；右柱为正确涨幅百分之四点一七，高约一百点一像素。两者相差约零点八三个百分点。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="120" y="60" width="80" height="120" fill="var(--gold)" opacity="0.9"></rect>
    <rect x="250" y="79.9" width="80" height="100.1" fill="var(--accent)" opacity="0.85"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">通胀率（%，零基线，每 1 个百分点 = 24 像素）</text>
      <text x="140" y="56">5.00</text>
      <text x="270" y="76">4.17</text>
      <text x="104" y="200">误读：指数点差当%</text>
      <text x="234" y="200">正解：125 ÷ 120 − 1</text>
      <text x="60" y="36">同类错误：把"失业率 5%"读作总人口的 5%（分母应是劳动力）</text>
    </g>
  </svg>
  <figcaption>图 1：同一个 CPI 变化（120 → 125）的两种读数——把 5 个指数点直接当 5%（错误）与 125 ÷ 120 − 1 = 4.17%（正确），零基线、每百分点 24 像素。差 0.83 个百分点在低通胀年份足以改变对政策与收益率的判断；图下另列分母误用的同类例子。数值为教学假设。</figcaption>
</figure>

## 稳健性与失败条件

- 口径变化后直接拼接长期序列，会把定义变化误读成经济变化。
- 只看指数水平而不看基期和链式加权方法，可能得出错误涨幅。
- 用初次发布值或最新修订值混搭，可能产生前视偏差或不可复现结果。
- 忽略季调、工作日和闰年影响，会把日历效应当成趋势。
- 汇率、单位和四舍五入错误会放大跨国比较的误差。
- 样本选择、幸存者偏差和缺失机制会让描述统计失去代表性。

## 复现与检查清单

1. 记录来源、指标代码、定义和分母。
2. 写明单位、币种、价格基期和量纲。
3. 确认频率、观察期、发布日期和取得时间。
4. 检查是否季调、是否工作日调整、是否年化。
5. 区分名义与实际、存量与流量、水平与增长率。
6. 核对地理范围、机构口径和修订版本。
7. 标明缺失、零、停发和估算值。
8. 保存原始数据与变换步骤，确保他人可以复算。

明确写出单位是数值可比较的前提：国际单位制用七个基本单位定义测量，这是 NIST 物理测量实验室的口径[2]。

## 结论强度

完成上述检查后，才能说两个数字在何种意义上可比。口径一致只支持描述性比较；它不自动证明因果、预测能力或政策效果。若定义不同，应先调整或明确限制，而不是把差异解释成经济结论。

<!-- kp-supplement:start -->
## 知识点精读

### 单位

**定义**：单位是测量量的标准，如元、吨、千瓦时、百分比和指数点，决定数值含义和可比性。

**机制**：单位换算、量纲和计价基础影响计算；混用单位会造成数量级错误，实际与名义、总量与人均需区分。

**例子**：例如把亿元当成万元会放大一万倍，把百分比当成小数会改变结果。

**边界**：单位不是标签；隐形单位、汇率和指数基期会误导，图表轴标签缺失也常造成误读，计算前应做量纲检查。

### 币种

**定义**：币种是货币的计价单位，不同币种的数据需换算到共同币种或用汇率调整。

**机制**：汇率、时点和名义/实际价值影响比较；本币、美元和特别提款权等口径不同，换算可能引入波动。

**例子**：例如比较各国 GDP 用市场汇率或购买力平价，结果差异很大。

**边界**：币种不是简单换算；汇率时点、通胀和管制会造成偏差，PPP 也不适合所有比较，跨境数据需说明汇率来源和日期。

### 存量流量

**定义**：存量是某一时点的数量，流量是一段时期内的变化量；流量累积成存量，存量变动等于流入减流出。

**机制**：GDP、收入是流量，债务、资产、人口是存量；比率如债务/GDP 混合存量和流量，需注意期限和估值。

**例子**：例如每年投资是流量，累积的资本存量是时点值；赤字是流量，债务是存量。

**边界**：存量流量不能混用；把流量当存量会误判规模，重估、汇率和折旧使存量变动不等于简单流量，比率也要说明分子分母口径。

### 频率

**定义**：频率是数据观察的时间间隔，如日、月、季、年，影响波动、样本量和可比性。

**机制**：高频数据样本多但噪声和微观结构偏差大，低频数据平滑但可能掩盖转折；混频需对齐或模型处理。

**例子**：例如日收益波动高于年化后的月收益，季度 GDP 比月度指标更平滑。

**边界**：频率不是越高越好；日度数据有周末和节假日缺口，低频数据修订多，频率转换会引入插值和聚合误差，不能直接比较。

### 季调

**定义**：季调是去除季节性因素（天气、节假日、生产周期）以显示趋势和周期的方法。

**机制**：常用 X-13ARIMA-SEATS 等方法估计季节因子；季调数据适合环比，原始数据适合同比或特定分析。

**例子**：例如零售在春节前后波动大，季调后更能看出潜在趋势。

**边界**：季调不是删除现实；方法、样本和修订会改变结果，季调数据也可能被误读为真实水平，异常季节和结构变化会使因子失效。

### 发布日期

**定义**：发布日期是数据首次公布的时间，决定市场何时能看到信息，常伴随发布日历和 embargo。

**机制**：数据有初值、修正和最终值，发布时点与统计期不同；市场反应取决于预期差和修正。

**例子**：例如 GDP 初值在季后数周发布，随后多次修订，交易者关注发布时点而非仅数值。

**边界**：发布日期不是数据日期；时区、延迟和泄露会造成信息优势，初值可能噪声大，事后用最终值回测会产生前视偏差。

### 修订

**定义**：修订是统计机构对已发布数据的更新，因新信息、方法变化或基准年调整。

**机制**：修订会影响历史序列、增长率和模型参数；初值与最终值差异可能很大，修订方向也有系统性。

**例子**：例如就业数据初值后来被大幅下修，改变对周期的判断。

**边界**：修订不是错误修正那么简单；方法变更和基准调整会造成断点，实时数据与最终数据不同，回测应用当时可得数据而非最终版。

### 缺失与异常

**定义**：缺失是变量没有观察值，异常是明显偏离分布或机制的观察，可能来自错误、极端事件或结构变化。

**机制**：缺失机制分为随机、条件随机和非随机；异常需区分错误与真实极端，处理方法包括删除、插补、截尾和稳健统计。

**例子**：例如调查漏答和传感器故障造成缺失，金融危机中的极端收益是真实尾部而非错误。

**边界**：缺失和异常不能一律删除；删除会偏样本，插补会制造虚假信息，异常可能是最重要信号，处理需说明机制和敏感性。
### 数据与制度核对：数据单位

把“数据单位”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“统计口径”时尤其要写明基期和折算方法。

第三是制度边界。存量与流量在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：数据单位

学习“数据单位”最容易停在定义。真正要练的是把它和“统计口径”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“存量与流量”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，数据单位的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，统计口径的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“数据单位”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“统计口径”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->


### 知识点逐项互查（RES-M04）

本模块登记了 8 个知识点：单位、币种、存量流量、频率、季调、发布日期、修订、缺失与异常。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 单位（关联主文：RES-001、RES-002、RES-003、RES-004、RES-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 币种（关联主文：RES-001、RES-002、RES-003、RES-004、RES-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 存量流量（关联主文：RES-001、RES-002、RES-003、RES-004、RES-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 频率（关联主文：RES-001、RES-002、RES-003、RES-004、RES-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 季调（关联主文：RES-001、RES-002、RES-003、RES-004、RES-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 发布日期（关联主文：RES-001、RES-002、RES-003、RES-004、RES-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 修订（关联主文：RES-001、RES-002、RES-003、RES-004、RES-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 缺失与异常（关联主文：RES-001、RES-002、RES-003、RES-004、RES-007）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：数据修订、历史版本与实时信息集（RES-080）。
- 相关与推荐阅读（本文未设必需先修）：存量与流量（RES-002）、频率与时间对齐（RES-003）、季调与数据修订（RES-004）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">数据单位与统计口径：机制链</title>
    <desc id="fig-batch-chain-desc">数据单位与统计口径 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数据单位与统计口径：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">同名指标可能有不同分</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">母、单位、频率和季调…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">同名指标可能有不同</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">分母、单位、频率和</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">季调口径；区分前先</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">确认定义，缺失值不</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">能填成零。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据与定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数据与定义：###</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">单位与分母 水平：人…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数据与定义：###</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单位与分母</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">水平：人数、金额、</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数点； 比率：失业</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">率、利率、增长率…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据与定义</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">单位与分母 水平：人</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数、金额、指数点…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单位与分母</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">水平：人数、金额、</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数点； 比率：失业</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">率、利率、增长率，</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必须说明分母…</text>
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
  <figcaption>图 2：数据单位与统计口径的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">数据单位与统计口径：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数据单位与统计口径：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">口径变化后直接拼接长期序列，会把</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义变化误读成经济变化。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相关与推荐阅读（本文未设必需先修</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">）：存量与流量（RES-002）、频率与</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">时间对齐（RES-003）、季调与数据</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">修订（RES-004）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：数据单位与统计口径的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">数据单位与统计口径：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数据单位与统计口径：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">同名指标可能有不同分母、</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单位、频率和季调口径；比…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">口径变化后直接拼接长期序</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">列，会把定义变化误读成经…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相关与推荐阅读（本文未设必需先修）：存</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">量与流量（RES-002）、频率与时间对齐（…</text>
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
  <figcaption>图 4：数据单位与统计口径的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-res-001-gdp-pc-current-5-zh-t wbf-res-001-gdp-pc-current-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-res-001-gdp-pc-current-5-zh-t">人均 GDP（现价美元）：五国（1960—2025）</title>
<desc id="wbf-res-001-gdp-pc-current-5-zh-d">世界银行人均 GDP（现价美元）年度序列，按千美元换算；1960—2025 年五国完整年度观测，共 66 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 47.8,215.3 53.7,215.3 59.5,215.3 65.4,215.3 71.2,215.3 77.1,215.3 82.9,215.3 88.8,215.3 94.6,215.3 100.5,215.2 106.3,215.2 112.2,215.2 118.0,215.2 123.8,215.2 129.7,215.1 135.5,215.1 141.4,215.1 147.2,215.2 153.1,215.1 158.9,215.1 164.8,215.1 170.6,215.1 176.5,215.0 182.3,215.0 188.2,214.9 194.0,214.9 199.8,215.0 205.7,214.9 211.5,214.9 217.4,214.9 223.2,214.8 229.1,214.8 234.9,214.8 240.8,214.6 246.6,214.4 252.5,214.2 258.3,214.0 264.2,214.0 270.0,213.9 275.8,213.7 281.7,213.6 287.5,213.4 293.4,213.1 299.2,212.7 305.1,212.3 310.9,211.7 316.8,210.6 322.6,209.2 328.5,208.6 334.3,207.3 340.2,205.4 346.0,204.1 351.8,202.8 357.7,201.7 363.5,201.0 369.4,200.9 375.2,199.6 381.1,197.7 386.9,197.2 392.8,196.7 398.6,192.7 404.5,192.6 410.3,192.6 416.2,192.0 422.0,191.0"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,210.1 47.8,210.0 53.7,209.7 59.5,209.5 65.4,209.1 71.2,208.7 77.1,208.1 82.9,207.8 88.8,207.2 94.6,206.6 100.5,206.2 106.3,205.5 112.2,204.7 118.0,203.6 123.8,202.7 129.7,201.7 135.5,200.3 141.4,198.8 147.2,196.8 153.1,194.9 158.9,193.3 164.8,190.8 170.6,190.0 176.5,188.0 182.3,185.2 188.2,183.3 194.0,181.8 199.8,180.1 205.7,177.7 211.5,175.1 217.4,173.3 223.2,172.5 229.1,170.6 234.9,168.9 240.8,166.6 246.6,164.8 252.5,162.6 258.3,160.0 264.2,157.5 270.0,154.6 275.8,151.4 281.7,150.0 287.5,148.4 293.4,145.8 299.2,141.9 305.1,137.6 310.9,133.8 316.8,130.7 322.6,129.8 328.5,132.2 334.3,129.7 340.2,127.2 346.0,124.3 351.8,121.5 357.7,118.2 363.5,115.2 369.4,113.2 375.2,109.6 381.1,104.6 386.9,100.4 392.8,101.8 398.6,89.5 404.5,77.9 410.3,69.8 416.2,63.5 422.0,56.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,214.5 47.8,214.3 53.7,214.2 59.5,214.0 65.4,213.8 71.2,213.6 77.1,213.4 82.9,213.0 88.8,212.6 94.6,212.2 100.5,211.7 106.3,211.3 112.2,210.0 118.0,208.1 123.8,207.4 129.7,206.8 135.5,205.9 141.4,203.8 147.2,199.2 153.1,198.7 158.9,198.0 164.8,196.4 170.6,197.8 176.5,196.3 182.3,195.3 188.2,194.2 194.0,184.0 199.8,177.4 205.7,169.5 211.5,169.9 217.4,169.0 223.2,162.5 229.1,157.8 234.9,150.0 240.8,143.5 246.6,136.2 252.5,145.0 258.3,151.4 264.2,157.5 270.0,150.1 275.8,145.3 281.7,153.9 287.5,156.7 293.4,152.3 299.2,147.2 305.1,148.1 310.9,151.3 316.8,151.7 322.6,144.4 328.5,141.9 334.3,135.4 340.2,128.8 346.0,127.9 351.8,142.5 357.7,146.4 363.5,152.5 369.4,144.5 375.2,145.5 381.1,143.8 386.9,142.4 392.8,143.0 398.6,142.1 404.5,152.8 410.3,153.3 416.2,155.8 422.0,152.0"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,213.4 47.8,213.1 53.7,212.9 59.5,212.8 65.4,212.5 71.2,212.3 77.1,212.1 82.9,212.1 88.8,211.9 94.6,211.4 100.5,210.5 106.3,209.8 112.2,208.7 118.0,206.5 123.8,205.5 129.7,204.4 135.5,203.7 141.4,201.8 147.2,198.7 153.1,195.5 158.9,194.0 164.8,197.4 170.6,197.9 176.5,198.0 182.3,199.0 188.2,198.7 194.0,191.6 199.8,185.9 205.7,183.7 211.5,184.0 217.4,176.0 223.2,174.1 229.1,168.6 234.9,170.3 240.8,167.5 246.6,159.5 252.5,161.5 258.3,167.7 264.2,167.1 270.0,167.9 275.8,173.2 281.7,173.3 287.5,170.5 293.4,161.3 299.2,154.5 305.1,153.6 310.9,150.2 316.8,140.8 322.6,133.7 328.5,140.5 334.3,140.7 340.2,131.4 346.0,136.5 351.8,132.1 357.7,129.0 363.5,141.3 369.4,139.5 375.2,134.8 381.1,128.8 386.9,130.9 392.8,131.2 398.6,122.4 404.5,125.9 410.3,118.0 416.2,115.2 422.0,107.4"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 47.8,215.3 53.7,215.3 59.5,215.3 65.4,215.2 71.2,215.2 77.1,215.3 82.9,215.3 88.8,215.3 94.6,215.2 100.5,215.2 106.3,215.2 112.2,215.2 118.0,215.2 123.8,215.1 129.7,215.2 135.5,215.1 141.4,215.1 147.2,215.1 153.1,215.0 158.9,215.0 164.8,215.0 170.6,214.9 176.5,214.9 182.3,214.9 188.2,214.9 194.0,214.9 199.8,214.8 205.7,214.8 211.5,214.8 217.4,214.8 223.2,214.9 229.1,214.9 234.9,214.9 240.8,214.8 246.6,214.8 252.5,214.7 258.3,214.7 264.2,214.7 270.0,214.7 275.8,214.7 281.7,214.6 287.5,214.6 293.4,214.5 299.2,214.3 305.1,214.2 310.9,214.0 316.8,213.6 322.6,213.7 328.5,213.5 334.3,213.1 340.2,212.9 346.0,212.9 351.8,212.9 357.7,212.7 363.5,212.6 369.4,212.4 375.2,212.0 381.1,212.0 386.9,211.8 392.8,212.1 398.6,211.5 404.5,211.4 410.3,211.1 416.2,210.9 422.0,210.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">97.2 千美元（现价）</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-7.1 千美元（现价）</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：人均 GDP（现价美元）：五国（1960—2025）。单位：千美元（现价）；样本：1960—2025 年5国完整年度序列，共 66 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（NY.GDP.PCAP.CD），见来源[12]；可复算数据表：docs/data-verification/wb-res-001-gdp-pc-current.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-res-001-gni-pc-ppp-6-zh-t wbf-res-001-gni-pc-ppp-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-res-001-gni-pc-ppp-6-zh-t">人均 GNI（PPP，现价国际元）：五国（1990—2025）</title>
<desc id="wbf-res-001-gni-pc-ppp-6-zh-d">世界银行人均 GNI（购买力平价，现价国际元）年度序列，按千国际元换算；1990—2025 年五国完整年度观测，共 36 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 52.9,215.1 63.7,214.8 74.6,214.5 85.4,214.1 96.3,213.8 107.1,213.4 118.0,213.0 128.9,212.7 139.7,212.3 150.6,211.8 161.4,211.3 172.3,210.7 183.1,210.0 194.0,209.1 204.9,208.0 215.7,206.5 226.6,204.7 237.4,203.2 248.3,202.0 259.1,200.4 270.0,198.6 280.9,196.8 291.7,195.4 302.6,194.0 313.4,193.2 324.3,191.9 335.1,190.3 346.0,188.1 356.9,185.8 367.7,184.7 378.6,180.1 389.4,176.3 400.3,172.4 411.1,168.9 422.0,165.0"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,174.9 52.9,174.1 63.7,172.3 74.6,170.8 85.4,168.5 96.3,166.3 107.1,163.8 118.0,160.9 128.9,158.0 139.7,155.1 150.6,151.4 161.4,149.8 172.3,148.5 183.1,146.1 194.0,142.0 204.9,137.6 215.7,132.9 226.6,130.8 237.4,130.7 248.3,133.1 259.1,129.5 270.0,126.3 280.9,122.6 291.7,120.5 302.6,116.6 313.4,113.9 324.3,112.6 335.1,108.7 346.0,103.7 356.9,99.5 367.7,101.6 378.6,89.0 389.4,77.1 400.3,71.0 411.1,64.9 422.0,56.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,180.4 52.9,178.2 63.7,177.1 74.6,176.2 85.4,175.2 96.3,173.4 107.1,171.0 118.0,169.9 128.9,170.4 139.7,170.1 150.6,167.0 161.4,165.7 172.3,164.5 183.1,163.2 194.0,160.5 204.9,157.9 215.7,154.9 226.6,152.1 237.4,151.8 248.3,155.2 259.1,151.8 270.0,150.1 280.9,147.5 291.7,143.5 302.6,142.6 313.4,139.8 324.3,140.6 335.1,138.8 346.0,137.3 356.9,136.0 367.7,136.6 378.6,131.2 389.4,124.0 400.3,117.6 411.1,114.6 422.0,111.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,182.0 52.9,179.5 63.7,178.2 74.6,178.0 85.4,176.4 96.3,175.0 107.1,174.0 118.0,173.2 128.9,171.9 139.7,170.1 150.6,168.3 161.4,166.3 172.3,165.0 183.1,163.6 194.0,160.1 204.9,158.9 215.7,154.1 226.6,150.3 237.4,147.8 248.3,148.6 259.1,144.8 270.0,137.7 280.9,136.3 291.7,133.3 302.6,129.8 313.4,128.7 324.3,122.5 335.1,118.0 346.0,112.6 356.9,107.3 367.7,109.7 378.6,101.6 389.4,89.1 400.3,84.0 411.1,80.6 422.0,77.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.0 52.9,215.0 63.7,214.8 74.6,214.7 85.4,214.6 96.3,214.4 107.1,214.2 118.0,214.1 128.9,213.9 139.7,213.6 150.6,213.5 161.4,213.3 172.3,213.2 183.1,212.8 194.0,212.5 204.9,212.0 215.7,211.5 226.6,211.0 237.4,210.8 248.3,210.4 259.1,209.9 270.0,209.4 280.9,208.8 291.7,208.5 302.6,208.2 313.4,207.8 324.3,207.1 335.1,206.5 346.0,205.6 356.9,204.8 367.7,205.2 378.6,203.3 389.4,201.3 400.3,199.7 411.1,198.1 422.0,196.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">97 千国际元（PPP，现价）</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-6.1 千国际元（PPP，现价）</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：人均 GNI（PPP，现价国际元）：五国（1990—2025）。单位：千国际元（PPP，现价）；样本：1990—2025 年5国完整年度序列，共 36 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（NY.GNP.PCAP.PP.CD），见来源[13]；可复算数据表：docs/data-verification/wb-res-001-gni-pc-ppp.csv。</figcaption>
</figure>

## 练习

1. **指数涨幅。** 某价格指数从 120 上升到 125，涨幅是多少？为什么不能说是 5%？
2. **分母。** 失业人数 850 万、劳动力 1.70 亿、总人口 3.4 亿。失业率是多少？为什么不能把 850 万除以总人口？
3. **缺失与零。** 一个月度序列某月没有公布数据。把它填成 0 会带来什么后果？应如何记录？
4. 用 100 字说明《数据单位与统计口径》里的核心指标，必须写出分母和单位。
5. 把“数据单位”与“统计口径”各写成一个可观察变量，并指出二者的时间差。
6. 给“存量与流量”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《数据单位与统计口径》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《数据单位与统计口径》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《数据单位与统计口径》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《数据单位与统计口径》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
11. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“数据单位”相关来源是否真的支持原句，一项查反事实是否可证伪。
12. **来源复核（高阶）。** 在《数据单位与统计口径》中，核心来源[1]《Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Ter…》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 请结合《数据单位与统计口径》的核心概念，说明本文与同模块另一篇文章在问题、证据或边界上的一个区别，并写出一个会使结论外推失效的条件。

<details>
<summary>参考答案</summary>

**1.** 涨幅为 `125/120 - 1 ≈ 4.17%`。5 是指数点差；指数水平不是百分比，不能直接当作涨幅。

**2.** 失业率为 `850 万 / 1.70 亿 = 5.0%`；分母是劳动力，不是总人口。用总人口会得到另一个比例，不能称为失业率。

**3.** 填 0 会把“未知”误写成“没有发生”，压低均值、扭曲增长率和相关性。应保留缺失，记录未公布原因，并在分析中说明处理方式。

**12.** 参考答案：来源[1]为 OpenStax 的《Introductory Statistics 2e, 1.1 Definitions of Statistics, Probability, and Key Terms》（https://openstax.org/books/introductory-statistics-2e/pages/1-1-definitions-of-statistics-probability-and-key-terms，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：结合本文的核心内容：例子：例如把亿元当成万元会放大一万倍，把百分比当成小数会改变结果。 作答时还应写出边界或反例：例子：例如把亿元当成万元会放大一万倍，把百分比当成小数会改变结果。 与同模块文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-001-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 数据是变量的取值；总体是研究对象的集合，样本是总体的子集；变量分为定性分类和定量数值。 |
| [2] NIST Physical Measurement Laboratory | 国际单位制用七个基本单位定义测量；明确单位是数值可比较的前提。 |
| [3] Office for National Statistics (UK) | 季调用于去除日历和季节造成的规律性变化，以便观察趋势；季调与未季调序列不能直接混用。 逐字原文（2026-11-04 抓取页面）：“The purpose of seasonal adjustment is to remove systematic calendar-related variation associated with the time of the year, that is, seasonal effects. This facilitates comparisons between consecutive time periods.”该句只说明季调去除与年内时点相关的系统性日历变异、便于相邻期间比较，未规定季调与未季调序列不得混用。 |
| [4] NIST | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“B-READY: Utility Services: Overall Score”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Net bilateral aid flows from DAC donors, Ireland (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Net bilateral aid flows from DAC donors, Iceland (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Net bilateral aid flows from DAC donors, Italy (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Net bilateral aid flows from DAC donors, Japan (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于说明同名指标的单位与价格口径：现价美元序列同时包含实际产出、通胀与汇率变化，不能直接当作实际增长率使用。 |
| [13] 世界银行 | 用于与人均 GDP（现价美元）对照，说明 GNI/GDP、PPP/市场汇率两组口径差别；指标名称相近，数值与含义并不相同。 |

## 来源

1. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “1.1 Definitions of Statistics, Probability, and Key Terms.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/1-1-definitions-of-statistics-probability-and-key-terms>（访问日期：2026-10-30）
2. National Institute of Standards and Technology. “SI Units.” <https://www.nist.gov/pml/owm/metric-si/si-units>（访问日期：2026-10-30）
3. Office for National Statistics. “Seasonal adjustment.” Open Government Licence v3.0. <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment>（访问日期：2026-10-30）
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *B-READY: Utility Services: Overall Score — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.US.OS>（访问日期：2026-12-19）
8. World Bank. *Net bilateral aid flows from DAC donors, Ireland (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.IRLL.CD>（访问日期：2026-12-19）
9. World Bank. *Net bilateral aid flows from DAC donors, Iceland (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.ISLL.CD>（访问日期：2026-12-19）
10. World Bank. *Net bilateral aid flows from DAC donors, Italy (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.ITAL.CD>（访问日期：2026-12-19）
11. World Bank. *Net bilateral aid flows from DAC donors, Japan (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.JPNL.CD>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator NY.GDP.PCAP.CD: GDP per capita (current US$)*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.PCAP.CD>（访问日期：2026-12-21）
13. World Bank. *World Bank Open Data indicator NY.GNP.PCAP.PP.CD: GNI per capita, PPP (current international $)*. World Bank. <https://data.worldbank.org/indicator/NY.GNP.PCAP.PP.CD>（访问日期：2026-12-21）
