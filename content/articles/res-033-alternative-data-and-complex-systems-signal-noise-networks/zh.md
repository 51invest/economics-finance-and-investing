---
lang: zh-CN
title: 另类数据与复杂系统：信号、噪声与网络
slug: alternative-data-and-complex-systems-signal-noise-networks
summary: >-
  另类数据不是“更多数据”，而是“不同生成过程的数据”：卫星图像、刷卡、招聘、航运和社交文本。复杂系统则提醒我们，变量之间有反馈、阈值和网络传染，线性外推经常失效。
---

## 研究问题

另类数据能否提供传统数据看不到的信号？答案取决于三个问题：数据覆盖谁、由什么行为生成、噪声有多大。复杂系统进一步提醒：信号可能通过阈值、反馈和网络放大或消失，不能用线性回归外推[1]。

## 数据

卫星图像、信用卡交易、招聘广告、船舶定位、社交文本、传感器等。要记录覆盖范围、时间跨度、采样频率、缺失机制和许可条款。覆盖偏差可能比噪声更危险：只看到大城市或只看到活跃用户，结论就会偏[2]。

## 方法

信噪比可以写成：

$$
SNR = \frac{Signal}{Noise}
$$

若信号均值 60、噪声标准差 40，SNR 为 1.5。复杂系统分析还要看网络度分布、聚类系数、阈值和反馈回路；这些结构会让同样的冲击在不同节点产生不同结果[3]。

## 结果

假设某招聘数据能提前 2 周预测行业就业，但只覆盖上市公司总部所在城市。样本内相关性 0.6，扩展到全国后降到 0.2，说明覆盖偏差主导。另一个网络模型中，少数高连接节点倒下会引发连锁违约，线性模型会低估尾部风险。

## 稳健性

换覆盖范围、换时间窗口、换频率、换网络构建方式，检查结论是否稳定。另类数据常有“数据挖掘”风险：试了很多信号才挑出一个显著结果，需要多重检验校正和样本外验证[4]。

## 局限

第一，覆盖偏差；第二，生成机制变化；第三，许可与隐私限制；第四，噪声与缺失；第五，网络结构不稳定；第六，过拟合。出现这些条件时，另类数据可能只是“新瓶子装旧噪声”。

## 复现

记录数据来源、覆盖、清洗和特征构建；报告样本内与样本外结果；检查多重比较；把网络结构与阈值假设公开。复现不是重复相关性，而是让读者能判断信号在什么条件下成立。

## 延伸判读

另类数据的第一问不是“数据有多大”，而是“谁被覆盖、谁被漏掉”。用一线城市的外卖数据推断全国消费，会把城市白领的节奏当成全国节奏；用应用下载量预测收入，会把渠道刷量和自然需求混在一起。先做覆盖审计：样本来源、时间跨度、缺失机制和选择偏差；再做信噪审计：信号变化能否与噪声区分，阈值是否稳定；最后做网络审计：一个节点的异常会不会沿供应链或社交关系放大。三步都过，才谈预测；只过一步，结论最多是假设。


## 图表

<figure>
  <svg role="img" aria-labelledby="fig-res-033-1-title fig-res-033-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-033-1-title">另类数据到信号的机制链</title>
    <desc id="fig-res-033-1-desc">数据生成 覆盖，清洗与特征 信噪，网络与阈值 传染。信号 60、噪声 40 时 SNR 1.5；噪声升到 60 时 SNR 1.0。单位：数值，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">SNR=Signal/Noise；60/40=1.5</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">数据生成</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">覆盖</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">用户</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">地点</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">清洗与特征</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">信噪</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">缺失</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">偏差</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">网络与阈值</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">传染</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">节点</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">反馈</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">新数据的第一步是问“谁被看见”</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">信号 60、噪声 40 时 SNR 1.5；噪声升到 60 时 SNR 1.0</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：数值，数字为教学假设</text>
  </svg>
  <figcaption>图 1：数据生成 覆盖，清洗与特征 信噪，网络与阈值 传染。信号 60、噪声 40 时 SNR 1.5；噪声升到 60 时 SNR 1.0。单位：数值，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-033-2-title fig-res-033-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-033-2-title">覆盖偏差算例</title>
    <desc id="fig-res-033-2-desc">覆盖偏差算例。样本内：覆盖 一线城市，相关性 0.6，结论 高估；扩展后：Coverage 全国，Correlation 0.2，Verdict 减弱。覆盖范围改变后相关性大幅下降，说明样本内结果受选择偏差影响。单位：相关系数，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">0.6→0.2</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">样本内</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">覆盖</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">一线城市</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">相关性</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0.6</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">结论</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">高估</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">扩展后</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">覆盖</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">全国</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">相关性</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0.2</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">结论</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">减弱</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">覆盖范围改变后相关性大幅下降，说明样本内结果受选择偏差影响</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：相关系数，数字为教学假设</text>
  </svg>
  <figcaption>图 2：覆盖偏差算例。样本内：覆盖 一线城市，相关性 0.6，结论 高估；扩展后：Coverage 全国，Correlation 0.2，Verdict 减弱。覆盖范围改变后相关性大幅下降，说明样本内结果受选择偏差影响。单位：相关系数，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-033-3-title fig-res-033-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-033-3-title">线性模型与网络模型的对比</title>
    <desc id="fig-res-033-3-desc">线性模型与网络模型的对比。线性模型：冲击 等比例，传播 平滑，尾部 低估；网络模型：冲击 阈值，传播 连锁，尾部 放大。网络结构会让小冲击通过高连接节点放大；线性模型容易低估尾部。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">线性模型</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">冲击</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">等比例</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">传播</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">平滑</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">尾部</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">低估</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">网络模型</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">冲击</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">阈值</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">传播</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">连锁</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">尾部</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">放大</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">网络结构会让小冲击通过高连接节点放大；线性模型容易低估尾部</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：线性模型与网络模型的对比。线性模型：冲击 等比例，传播 平滑，尾部 低估；网络模型：冲击 阈值，传播 连锁，尾部 放大。网络结构会让小冲击通过高连接节点放大；线性模型容易低估尾部。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-033-4-title fig-res-033-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-033-4-title">另类数据研究有效的 6 个条件</title>
    <desc id="fig-res-033-4-desc">另类数据研究有效的 6 个条件。覆盖代表；机制稳定；许可合规；噪声可控；网络结构已知；样本外验证。6 项缺一，新数据可能只是新噪声；是否可用取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对覆盖、生成机制、许可与验证</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">覆盖代表</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">样本偏差</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">机制稳定</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">生成过程</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">许可合规</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">隐私/条款</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">噪声可控</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">信噪比</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">网络结构已知</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">节点/阈值</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">样本外验证</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">多重检验</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项缺一，新数据可能只是新噪声；是否可用取决于这些条件</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：另类数据研究有效的 6 个条件。覆盖代表；机制稳定；许可合规；噪声可控；网络结构已知；样本外验证。6 项缺一，新数据可能只是新噪声；是否可用取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

## 判读清单

另类数据还要过一道“可解释性”检查：变量与目标之间若只有相关性、没有机制，换一个城市或时期就可能失效。把数据生成过程画出来，标出谁记录、为何记录、在什么环节被遗漏，往往比增加模型复杂度更有用。覆盖和机制说不清时，最稳妥的结论是“不能用它做因果推断”。


### 决策单：另类数据的覆盖与生成机制、信噪比与非线性、网络、阈值与传染 怎么放进同一张表

这张研究单先写“问题能否被证伪”。读《另类数据与复杂系统：信号、噪声与网络》时，把“另类数据的覆盖与生成机制”“信噪比与非线性”“网络、阈值与传染”分别写成问题、识别策略和可观察结果；三者不闭合，就不要开始收数据。这是研究文，先分清问题、识别策略和可复现结果。

先写另类数据的覆盖与生成机制的定义和测量：单位、样本、时间窗口、缺失值怎么处理？“把相关关系当成因果关系”常把相关关系写成因果关系；先问这个指标能不能被独立测量，再问它和信噪比与非线性是不是同一层次。

接着写信噪比与非线性与网络、阈值与传染的口径关系：先问它们是不是同一层次、同一单位、同一时点，再看样本、对照组和混淆因素。若没有识别策略，回归系数只是描述，不是因果效应。

RES-033｜然后把正文算例或复现放回同一张表：先抄下原始数值、单位、样本和步骤，按原步骤复算一次，再换一组参数。如果结果只在某一种编码下成立，说明测量比结论更值得写；把数据版本、代码和筛选规则一起留下。

RES-033｜最后写反证：若换样本、换时期或换度量，网络、阈值与传染消失，原来的机制还剩下什么？把失败条件写进研究单，读者才知道这条结论能推广到哪里。

RES-033｜再把样本选择放进来。幸存者偏差、缺失值、口径变更和多重比较都会让显著性虚高；先写数据是怎么进来的，再写模型是怎么选的，最后才写系数和置信区间。

RES-033｜如果只能保留一行，就保留网络、阈值与传染的复现条件：用什么数据、跑什么步骤、得到什么量级。其余解释可以压缩，这一行不能省；它决定读者能不能独立重做这项研究。

RES-033｜这张单子不是一次性作业。每读到一个新数字，就回到“另类数据的覆盖与生成机制”或“网络、阈值与传染”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

RES-033｜存档时把《另类数据与复杂系统：信号、噪声与网络》的“另类数据的覆盖与生成机制”与“网络、阈值与传染”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

RES-033｜来源怎么用：完整出处见文末来源。这条来自National Institute of Standards and Technology，只支撑方法或定义，不替代你的识别与复现。引用时把作者、标题、年份和访问日期写全，别把二手综述当成原始数据。

## 边界算例：SNR 1.5 的信号，经过三层网络还剩多少

设信号均值 60、噪声标准差 40，信噪比 1.5；若数据清洗把噪声降到 30，信噪比 2.0；若网络传播把冲击放大 1.5 倍，同时新增噪声 20，信噪比 90÷50=1.8。若三个节点中一个节点故障，网络聚类系数从 0.6 降到 0.4，冲击不再级联，但局部信号也更弱。

反转条件是“反馈和阈值让线性外推失效”：当系统接近阈值，微小冲击可能被放大；当网络稀疏，同样的冲击只影响局部。边界在于，另类数据是不同生成过程的数据，不是“更多数据”；复杂系统要看网络、阈值和反馈，不能只做线性回归。

以上数字均为教学假设，不是数据产品。

## 关联

- 继续读：另类数据的来源、实体匹配与幸存者偏差（RES-075）、网络溢出与系统性风险测度：连接、中心性与传染（RES-076）。
- 与 **RES-027 另类数据与复杂系统** 的关系：母文给出模块总框架；本文把「新数据的代表性、信噪比与网络传染」单独拆开，落到可计算的例子和适用条件上。
- 与 **RES-031 回归与计量：系数、标准误与因果** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「新数据的代表性、信噪比与网络传染」。
- 与 **RES-032 预测与机器学习：样本外、过拟合与基线** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「新数据的代表性、信噪比与网络传染」。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 信噪题：信号均值 60、噪声标准差 40。SNR 是多少？若噪声升到 60 呢？
2. 覆盖题：数据只覆盖一线城市，扩展到全国后相关性下降。最可能的原因是什么？
3. 条件题：列出另类数据研究失效的三项条件，并说明每项如何影响结论。
4. 用本文的框架说明「另类数据的覆盖与生成机制」与「信噪比与非线性」之间的因果链，并给出一个可观察指标。
5. 结合《另类数据与复杂系统：信号、噪声与网络》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. 结合《另类数据与复杂系统：信号、噪声与网络》：列出至少三项适用边界，并说明其中哪一项最容易被忽略。
7. 结合《另类数据与复杂系统：信号、噪声与网络》：构造一个反例，使本文的结论不成立；写清反例需要的条件。
8. 结合《另类数据与复杂系统：信号、噪声与网络》：如果只能保留一项检查，你会保留哪一项？说明它如何防止最严重的误判。
9. **反事实演算。** 从《另类数据与复杂系统：信号、噪声与网络》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
10. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《另类数据与复杂系统：信号、噪声与网络》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
11. **来源复核（高阶）。** 在《另类数据与复杂系统：信号、噪声与网络》中，核心来源[1]《NIST Research Data Framework (RDaF), NIST SP 1500-18r2》（National Institute of Standards and Tec…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：与 RES-027 另类数据与复杂系统 的关系：母文给出模块总框架；本文把「新数据的代表性、信噪比与网络传染」单独拆开，落到可计算的例子和适用条件上。请结合《另类数据与复杂系统：信号、噪声与网络》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 National Institute of Standards and Technology 的《NIST Research Data Framework (RDaF), NIST SP 1500-18r2》（https://nvlpubs.nist.gov/nistpubs/SpecialPublications/1500-18/NIST.SP.1500-18r2.html，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：与 RES-027 另类数据与复杂系统 的关系：母文给出模块总框架；本文把「新数据的代表性、信噪比与网络传染」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：另类数据不是“更多数据”，而是“不同生成过程的数据”：卫星图像、刷卡、招聘、航运和社交文本。 作答时还应写出边界或反例：设信号均值 60、噪声标准差 40，信噪比 1.5；若数据清洗把噪声降到 30，信噪比 2.0；若网络传播把冲击放大 1.5 倍，同时新增噪声 20，信噪比 90÷50=1.8。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-033-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] National Institute of Standards and Technology | 用于核对本文关于「另类数据与复杂系统」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] OECD Publishing, 2015 | 用于核对本文关于「另类数据与复杂系统」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] Cambridge University Press, 2016 | 用于核对本文关于「另类数据与复杂系统」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] European Journal for Philosophy of Science 3, 2013 | 用于核对本文关于「另类数据与复杂系统」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Child employment in services (% of economically active children ages 7-14)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Coverage of social safety net programs in poorest quintile (% of population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Coverage of social safety net programs in 2nd quintile (% of population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Coverage of social safety net programs in 3rd quintile (% of population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Coverage of social safety net programs in 4th quintile (% of population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. National Institute of Standards and Technology, *NIST Research Data Framework (RDaF), NIST SP 1500-18r2*, National Institute of Standards and Technology. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/1500-18/NIST.SP.1500-18r2.html
2. OECD, *Data-Driven Innovation: Big Data for Growth and Well-Being*, OECD Publishing, 2015. https://www.oecd-ilibrary.org/content/dam/oecd/en/publications/reports/2015/10/data-driven-innovation_g1g503d8/9789264229358-en.pdf
3. Albert-László Barabási, *Network Science*, Cambridge University Press, 2016. https://networksciencebook.com/
4. James Ladyman, James Lambert and Karoline Wiesner, *What is a Complex System?*, European Journal for Philosophy of Science 3, 2013. https://doi.org/10.1007/s13194-012-0056-8
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Child employment in services (% of economically active children ages 7-14) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SL.SRV.0714.ZS>（访问日期：2026-12-19）
8. World Bank. *Coverage of social safety net programs in poorest quintile (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/per_sa_allsa.cov_q1_tot>（访问日期：2026-12-19）
9. World Bank. *Coverage of social safety net programs in 2nd quintile (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/per_sa_allsa.cov_q2_tot>（访问日期：2026-12-19）
10. World Bank. *Coverage of social safety net programs in 3rd quintile (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/per_sa_allsa.cov_q3_tot>（访问日期：2026-12-19）
11. World Bank. *Coverage of social safety net programs in 4th quintile (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/per_sa_allsa.cov_q4_tot>（访问日期：2026-12-19）
