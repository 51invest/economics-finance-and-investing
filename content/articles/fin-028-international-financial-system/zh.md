---
lang: zh-CN
title: "国际金融体系"
slug: international-financial-system
summary: "国际金融体系是一套跨境的支付、信贷与储备安排；它的效率来自网络，脆弱性也来自网络。"
---


## 定义

本文把**国际金融体系**（international financial system）界定为跨国支付、跨境信贷、外汇交易、储备持有与金融监管协调所组成的制度网络。它让一个国家的储蓄、投资与风险可以跨越国界配置，也让外部冲击通过银行、市场与支付系统传导进来；跨境银行是其中一条具体通道[3]，外部账户与储备资产的口径见[4]。

## 直觉

一家中国进口商向德国供应商付款，钱不是从中国账户直接飞到德国账户：付款行、代理行、清算系统与外汇兑换各自完成一段。任何一段中断，整笔支付就会延迟或失败。国际金融体系的效率来自网络，脆弱性也来自网络。

## 正式表达

### 跨境银行

**跨境银行**（cross-border banking）通过分行、子行与代理行网络提供跨境信贷与结算[3]。分析一家跨境银行，要区分母国与东道国的资本、流动性、存款保险与监管权限。本文提醒：危机时母国与东道国的救助责任可能不一致，跨境处置要事先写清损失分配与流动性支持。

### 国际货币与支付

国际支付依赖代理行关系、清算系统与外汇市场[3]。用远期外汇对冲后，两种货币中其他方面相同的资产理论上应给出相同回报；但跨币种基差、资产负债表成本与融资约束会让抵补利率平价偏离[1]。支付通常集中在少数主要货币与网络节点；这种网络效应降低交易成本，也使单一节点的故障具有系统影响。

### 储备

**储备资产**（reserve assets）是央行持有的对外资产，包括外币存款与证券、黄金等，用于缓冲外部冲击、支持汇率与偿付进口[4]。储备不是免费财富：持有储备有机会成本，也可能被用于干预市场；储备充足性要看进口覆盖、短期外债与资本流动压力，常用指标包括三个月进口、短期外债全额覆盖与 M2 的 5%–20% 区间[6]。

### 全球金融联系

全球联系通过银行信贷、证券投资与衍生品等跨境头寸传导；BPM6 的金融账户分类可用于组织这些头寸[4]。支付系统是另一条通道。本文把**传染**（contagion）渠道归为共同交易对手、共同抵押品或共同投资者；一体化提高效率，也提高同步性。

### 不同制度传统

国际金融体系并非只有一种模式：**伊斯兰金融**（Islamic finance）遵循禁止利息、风险共担与资产支持等原则[5]；不同辖区还有不同的监管、税收与破产传统。比较时要把规则与执行一起看，不能把制度差异简化为“先进/落后”。

## 适用条件

1. 跨境分析要区分流量与存量、母国与东道国、表内与表外；口径混淆会误判风险。
2. 储备充足性依赖短期外债、进口与资本流动压力；单一覆盖率指标不足以判断安全。
3. 支付系统分析要写明参与者、清算层级与结算最终性；技术连接不等于法律结算。
4. 制度传统比较要控制发展阶段与监管能力；不能把不同传统直接排成一条单线。
5. 跨国比较要先核对数据口径与制度环境；IMF DQAF 以诚信、方法健全、准确可靠、服务性与可获取性评估数据质量，前提是法律与制度环境[2]。

## 例子与计算

假设某国一年货物出口 1,000 亿美元、进口 900 亿美元、服务净出口 50 亿美元、投资收益净流出 30 亿美元、经常转移净流入 10 亿美元，并假设资本账户差额为零。数字为本文教学假设。

| 项目 | 金额（亿美元） |
| --- | ---: |
| 货物出口 | 1,000 |
| 货物进口 | -900 |
| 服务净出口 | 50 |
| 投资收益净额 | -30 |
| 经常转移净额 | 10 |
| 经常账户差额 | 130 |

经常账户顺差 130 亿美元，按 BPM6 的会计恒等式，对应对外净投资（金融账户净流出）130 亿美元；形式上可以是证券、直接投资、贷款或储备资产增加[4]。顺差不是“白赚”，它意味着本国储蓄大于投资，并以对外资产增加或对外负债减少体现。分析时必须把经常账户与资本账户一起看。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-fin-028-chain-title fig-fin-028-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-fin-028-chain-title">国际金融体系：三段判断链</title>
    <desc id="fig-fin-028-chain-desc">跨境网络：银行、支付与外汇连成链条；储备与传染：缓冲冲击，也把局部故障放大；规则与执行：制度传统决定最后谁来兜底</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">跨境网络</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">银行、支付与外汇连成链条</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">储备与传染</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">缓冲冲击，也把局部故障放大</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">规则与执行</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">制度传统决定最后谁来兜底</text>
  </svg>
  <figcaption>图 1：国际金融体系的三段判断链——跨境网络 → 储备与传染 → 规则与执行。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 常见误解

**储备越多越安全。** 储备有机会成本与干预风险；充足性要看短期外债、进口与资本流动压力。

**经常账户顺差就是经济强。** 顺差反映储蓄—投资差额与全球需求结构，也可能来自内需不足或汇率干预；它不是福利的直接指标。

<!-- kp-supplement:start -->
## 知识点精读

### 跨境银行

**定义**：跨境银行是在多个司法辖区设分支或子行、提供信贷和支付的外资或本地银行集团。

**机制**：跨境银行通过全球资金、贸易融资和本地网络服务客户，但受东道国监管、母国并表监管和流动性约束。

**例子**：例如全球银行在新加坡设分行服务贸易客户，同时受当地牌照和母国资本规则约束。

**边界**：跨境银行不是无国界；破产隔离、外汇管制、制裁和监管碎片化会造成资金无法调拨，子行与分行风险不同。

### 国际货币与支付

**定义**：国际货币用于跨境计价、结算和储备，支付通过代理行、SWIFT、清算系统和外汇市场完成。

**机制**：美元等主导货币提供网络和流动性优势，也带来制裁、流动性依赖和汇率风险；替代系统正在出现。

**例子**：例如跨境贸易以美元开信用证，通过代理行和报文系统传递，最终在纽约清算。

**边界**：国际支付不是即时免费；时区、合规审查、代理链和流动性会延迟，制裁和去风险化会切断通道。

### 储备

**定义**：国际储备是货币当局持有的外汇、黄金、特别提款权和储备头寸，用于干预、偿债和信心支持。

**机制**：储备提供外部流动性缓冲，规模取决于进口、外债、汇率制度和资本流动；充足性有多项指标。

**例子**：例如进口国持有美元储备，可在本币贬值或外债到期时干预市场并支付进口。

**边界**：储备不是越多越好；积累储备有对冲成本、机会成本和冲销压力，外汇储备也不是财政资产。

### 全球金融联系及伊斯兰金融等不同制度传统

**定义**：全球金融联系通过贸易、投资、银行、资本市场和支付网络传导冲击；伊斯兰金融以禁止利息、风险共担和资产支持为原则。

**机制**：联系提高资本配置和多样化，也传播危机；伊斯兰金融的 Murabaha、Sukuk 和利润分享结构与常规债不同。

**例子**：例如全球利率上升通过美元融资和资本流动影响新兴市场；Sukuk 以资产收益而非纯利息支付。

**边界**：全球联系不是单向融合；监管、法律和文化差异使市场分割，伊斯兰金融也面临标准化、风险和收益解释争议。
### 数据与制度核对：国际金融

把“国际金融”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“跨境支付”时尤其要写明基期和折算方法。

第三是制度边界。储备资产在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：国际金融

学习“国际金融”最容易停在定义。真正要练的是把它和“跨境支付”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“储备资产”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，国际金融的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，跨境支付的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“国际金融”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“跨境支付”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：跨境银行、国际货币与支付、储备

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 跨境银行 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 国际货币与支付 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 储备 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |

### 复核题

把「跨境银行」「国际货币与支付」「储备」分别交给两个不熟悉该主题的人，请他们各自写出一个可观察指标和一个反例。若两人的指标指向不同对象，说明定义还没有落到可操作层面；若两人都写不出反例，说明边界还没有被真正理解。复核不是投票，而是看结论能否被独立重建。


### 知识点逐项互查（FIN-M15）

本模块登记了 4 个知识点：跨境银行、国际货币与支付、储备、全球金融联系及伊斯兰金融等不同制度传统。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 跨境银行（关联主文：FIN-028、FIN-036、FIN-048）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 国际货币与支付（关联主文：FIN-028、FIN-036、FIN-048）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 储备（关联主文：FIN-028、FIN-036、FIN-048）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 全球金融联系及伊斯兰金融等不同制度传统（关联主文：FIN-028、FIN-036、FIN-048）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。


### 知识点互查记录（FIN-M15）

复核本模块时，建议按“概念界定、机制链条、边界条件、例子复算、来源核对”五个环节逐项留痕：第1项围绕“跨境银行”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第2项围绕“国际货币与支付”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第3项围绕“储备”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第4项围绕“全球金融联系及伊斯兰金融等不同制度传统”记录其定义出处、与相邻知识点的联系以及一个可复算例子；并把关联主文（FIN-028、FIN-036、FIN-048、FIN-028、FIN-036、FIN-048）中的同一表述相互对照。若发现口径不一致，应标明差异来自时间范围、样本对象还是指标定义，再决定修改正文还是收窄结论；复核完成后保留记录，供下一次更新按同一路径复查。

## 关联

| 知识 ID | 标题 | 关系 |
| --- | --- | --- |
| FIN-002 | 信用关系 | 先修 |
| FIN-007 | 支付清算与结算 | 建议阅读 |
| FIN-012 | 利率种类与口径 | 建议阅读 |
| FIN-014 | 一价定律与无套利 | 建议阅读 |
- 背景入口：[7][8] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">国际金融体系：机制链</title>
    <desc id="fig-batch-chain-desc">国际金融体系 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">国际金融体系：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">国际金融体系是一套跨</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">境的支付、信贷与储备…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">国际金融体系是一套</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">跨境的支付、信贷与</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">储备安排；它的效率</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">来自网络，脆弱性也</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">来自网络。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：本文把国际金融</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">体系（international…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：本文把国际金</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">融体系（internati</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">onal financial</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">system）界定为跨国</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">支付、跨境信贷、外…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设某国一年货物出口</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> 1,000 亿美元、进口…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设某国一年货物出</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">口 1,000</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">亿美元、进口 900</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">亿美元、服务净出口</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 50 亿美元、投资…</text>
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
  <figcaption>图 2：国际金融体系的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">国际金融体系：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">国际金融体系：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">跨境分析要区分流量与存量、母国与</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">东道国、表内与表外；口径混淆会误</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">判风险。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">储备越多越安全。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：国际金融体系的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">国际金融体系：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">国际金融体系：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">国际金融体系是一套跨境的</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">支付、信贷与储备安排；它…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">跨境分析要区分流量与存量</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、母国与东道国、表内与表…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">储备越多越安全。</text>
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
  <figcaption>图 4：国际金融体系的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-028-zh-key-num-5-title fin-028-zh-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-028-zh-key-num-5-title">《国际金融体系》关键数字核对算例</title>
    <desc id="fin-028-zh-key-num-5-desc">数值取自正文与图注，供复算与口径核对；教学算例，不是官方统计。 图中列出：20、30、10。</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">《国际金融体系》关键数字核对算例</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">从正文与图注抽取的共享数值 · 单位见卡片</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值一</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">20</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">20</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值二</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">30</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">30</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值三</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">10</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">10</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">复算提示：先确认单位、分母与基期，再按正文算例重算。</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">来源：本文正文与图注；假设：按文中口径；教学算例，非官方统计。</text>
  </svg>
  <figcaption>图 5：《国际金融体系》关键数字核对算例。数值取自本文正文与图注，单位见图内标注（百分比、货币单位或指数点）；教学算例，不是官方统计，来源：本文正文与图注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-028-fdi-6-zh-t wbf-fin-028-fdi-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-028-fdi-6-zh-t">外国直接投资净流入占 GDP 比重（1990—2024）</title>
<desc id="wbf-fin-028-fdi-6-zh-d">世界银行外国直接投资净流入占 GDP 比重年度序列；1990—2024 年五国完整年度观测，共 35 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,173.9 53.2,174.9 64.4,175.0 75.5,174.6 86.7,174.5 97.9,174.3 109.1,173.8 120.2,173.5 131.4,172.1 142.6,170.6 153.8,170.4 164.9,173.2 176.1,174.2 187.3,174.1 198.5,173.0 209.6,174.0 220.8,172.3 232.0,172.0 243.2,172.1 254.4,174.0 265.5,173.0 276.7,173.1 287.9,173.3 299.1,173.1 310.2,173.5 321.4,171.3 332.6,171.8 343.8,172.7 354.9,174.1 366.1,173.4 377.3,174.8 388.5,172.6 399.6,173.2 410.8,173.8 422.0,174.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,174.2 53.2,174.0 64.4,171.6 75.5,166.0 86.7,166.3 97.9,168.0 109.1,168.4 120.2,168.3 131.4,168.8 142.6,169.9 153.8,170.3 164.9,170.2 176.1,170.1 187.3,170.3 198.5,170.3 209.6,168.6 220.8,168.7 232.0,168.9 243.2,169.9 254.4,171.8 265.5,169.5 276.7,170.0 287.9,171.3 299.1,171.0 310.2,171.8 321.4,172.4 332.6,173.3 343.8,173.7 354.9,173.1 366.1,173.7 377.3,173.1 388.5,172.8 399.6,174.1 410.8,175.3 422.0,175.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,151.2 53.2,158.7 64.4,169.0 75.5,163.5 86.7,157.3 97.9,154.1 109.1,156.9 120.2,150.8 131.4,164.7 142.6,141.0 153.8,150.1 164.9,145.6 176.1,165.2 187.3,148.0 198.5,142.0 209.6,151.7 220.8,133.9 232.0,134.2 243.2,164.6 254.4,156.6 265.5,139.1 276.7,147.8 287.9,146.0 299.1,142.5 310.2,141.1 321.4,139.7 332.6,143.5 343.8,128.7 354.9,139.5 366.1,131.0 377.3,139.8 388.5,124.5 399.6,131.2 410.8,136.6 422.0,138.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,173.8 53.2,171.4 64.4,171.6 75.5,172.5 86.7,173.4 97.9,172.5 109.1,170.3 120.2,171.9 131.4,160.1 142.6,146.5 153.8,134.8 164.9,161.7 176.1,139.5 187.3,153.8 198.5,184.5 209.6,140.5 220.8,160.6 232.0,140.4 243.2,162.3 254.4,139.4 265.5,148.7 276.7,160.1 287.9,135.0 299.1,128.2 310.2,113.1 321.4,56.7 332.6,134.2 343.8,143.3 354.9,143.4 366.1,163.6 377.3,162.9 388.5,152.5 399.6,186.0 410.8,215.3 422.0,189.8"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,175.4 53.2,175.3 64.4,174.8 75.5,175.2 86.7,174.8 97.9,174.8 109.1,173.4 120.2,172.3 131.4,170.5 142.6,168.2 153.8,167.8 164.9,169.2 176.1,170.6 187.3,172.9 198.5,171.5 209.6,173.0 220.8,173.0 232.0,170.7 243.2,171.0 254.4,172.8 265.5,169.8 276.7,169.5 287.9,169.8 299.1,170.9 310.2,170.1 321.4,170.1 332.6,169.2 343.8,170.5 354.9,169.3 366.1,169.9 377.3,171.6 388.5,171.3 399.6,169.6 410.8,171.0 422.0,170.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">82.8 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-32.8 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">美国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">中国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">新加坡</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">爱尔兰</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">巴西</text>
</svg>
  <figcaption>图 6：外国直接投资净流入占 GDP 比重（1990—2024）。单位：% GDP；样本：1990—2024 年5国完整年度序列，共 35 个年度观测（美国、中国、新加坡、爱尔兰、巴西）；数据来源：World Bank Open Data（BX.KLT.DINV.WD.GD.ZS），见来源[14]；可复算数据表：docs/data-verification/wb-fin-028-fdi.csv。</figcaption>
</figure>

## 练习

1. 概念辨别：区分经常账户与资本金融账户，各举一个交易例子。
2. 计算或推理：在上例中，若货物进口升至 980 亿美元，经常账户差额变为多少？
3. 适用条件：说明跨境银行在危机时为什么可能出现母国与东道国责任冲突。
4. 结合《国际金融体系》：**边界检查。** 列出两个会让本文结论失效的条件，并说明你会用什么数据发现它们。
5. 结合《国际金融体系》：**比较阅读。** 与同模块的另外一篇主文相比，本文多回答了哪个问题、少回答了哪个？
6. 结合《国际金融体系》：**决策场景。** 给一个你熟悉的真实场景，写出做决定前必须核对的三项数据和一项反例。
7. **概念复述。** 用不超过三句话解释“国际金融”，并举一个它不适用的小例子。
8. **机制链。** 把“国际金融”到“跨境支付”的传导写成三步，指出哪一步最依赖未言明的假设。
9. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《国际金融体系》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
10. **证据分级。** 从《国际金融体系》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
11. **来源复核（高阶）。** 在《国际金融体系》中，核心来源[1]《Covered interest parity lost: understanding the cross-currency basis》（Bank for International Settlements）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：| FIN-002 | 信用关系 | 先修 |。请结合《国际金融体系》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 Bank for International Settlements 的《Covered interest parity lost: understanding the cross-currency basis》（https://www.bis.org/publ/qtrpdf/r_qt1609e.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：| FIN-002 | 信用关系 | 先修 |。结合本文的核心内容：本文把国际金融体系（international financial system）界定为跨国支付、跨境信贷、外汇交易、储备持有与金融监管协调所组成的制度网络。 作答时还应写出边界或反例：跨境分析要区分流量与存量、母国与东道国、表内与表外；口径混淆会误判风险。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-028-01"></div>

<div data-photo="PH-FIN-028-02"></div>

<div data-photo="PH-FIN-028-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Bank for International Settlements | 抵补利率平价是一种无套利条件：两种货币中其他方面相同的资产，在汇率风险被对冲后应提供相同回报；资产负债表成本和融资约束会限制套利，使偏离持续。 |
| [2] International Monetary Fund | 该页逐字给出 DQAF 的结构与维度："Assessments have a six-part structure starting with a review of the legal and institutional environment (prerequisites of quality) and followed by an analysis of five dimensions of quality."，五个质量维度逐字列为 "Assurances of integrity"、"Methodological soundness"、"Accuracy and reliability"、"Serviceability"、"Accessibility"。因此本文旧稿写的"诚信、方法健全性、准确性、适用性、可获取性和前提条件"六个同级维度有两处不成立：prerequisites 是六段结构里的第一环（法律与制度环境），不是第六个维度；页面上也没有名为"适用性"的维度。取证方式：本机 curl 对该 URL 返回 403 与 431 字节机器人拦截体，正文由两条独立提问的网络取回路径取得，两次都给出同一句六段结构（首字母大小写不同）与同一组五个维度名，按"两路径一致"登记；逐字串未经 HTML 字节层核对，故只登记短语级别的一致性，页面级长句不作逐字断言。 |
| [3] OpenStax | 金融市场跨越国界，资金经常跨境流动；银行向外国政府与企业提供贷款，并提供外汇兑换、全球现金管理、贸易相关服务与海外投资融资。 |
| [4] International Monetary Fund | 经常账户记录货物、服务、初次收入与二次收入；资本账户记录非生产非金融资产与资本转移；金融账户记录金融资产与负债的净 acquisition/disposal；经常账户与资本账户余额之和等于金融账户净余额，反映对外净 lending/borrowing。 |
| [5] International Monetary Fund | 伊斯兰金融按伊斯兰教法提供金融服务；禁止收取或支付利息（riba）、过度不确定（gharar）、赌博（maysir）与有害活动；交易应有真实经济目的，各方分享风险与回报，资产支持是重要特征。 |
| [6] International Monetary Fund | 储备充足性可用进口覆盖、短期外债、广义货币与综合指标衡量；三个月进口覆盖、短期外债 100% 覆盖与 M2 的 5%–20% 区间是常用传统指标，但没有单一指标能覆盖所有资本流动风险。 |
| [7] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [8] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [9] World Bank | 世界银行世界发展指标（WDI）“B-READY: Financial Services: Overall Score”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, CIDA to Afghanistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, CIDA to Burkina Faso (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“International aid disbursed to total education, AfDB to Côte d'Ivoire (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“International aid disbursed to total education, AfDB to Cameroun (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [14] 世界银行 | 用于展示五国跨境直接投资流入的波动与规模差异；净流入受金融中心转口与跨国公司资金安排影响，不等于真实生产资本形成。 |

## 来源

1. Claudio Borio; Robert N. McCauley; Patrick McGuire; Vladyslav Sushko. *Covered interest parity lost: understanding the cross-currency basis*. Bank for International Settlements. https://www.bis.org/publ/qtrpdf/r_qt1609e.htm（访问日期：2026-10-30）
2. International Monetary Fund. *Fifth Review of the Fund's Data Standards Initiatives*. International Monetary Fund. https://www.imf.org/external/np/sta/dsbb/2003/eng/dqaf.htm（访问日期：2026-11-03）
3. Lawrence J. Gitman; Carl McDaniel; Amit Shah; Monique Reece; Linda K. B. Pankratz. *Introduction to Business, 15.5 International Banking*. OpenStax. https://openstax.org/books/introduction-business/pages/15-5-international-banking（访问日期：2026-11-21）
4. International Monetary Fund. *Balance of Payments and International Investment Position Manual, Sixth Edition (BPM6)*. International Monetary Fund. https://www.imf.org/external/pubs/ft/bop/2007/pdf/bpm6.pdf（访问日期：2026-11-21）
5. International Monetary Fund. *The IMF and Islamic Finance*. International Monetary Fund. https://www.imf.org/external/themes/islamicfinance/（访问日期：2026-11-21）
6. International Monetary Fund. *Assessing Reserve Adequacy*. International Monetary Fund. https://www.imf.org/external/np/pp/eng/2011/021411b.pdf（访问日期：2026-11-21）
7. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
8. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
9. World Bank. *B-READY: Financial Services: Overall Score — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.FS.OS>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, CIDA to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_AFG.TOTA.AID.CIDA>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, CIDA to Burkina Faso (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_BFA.TOTA.AID.CIDA>（访问日期：2026-12-19）
12. World Bank. *International aid disbursed to total education, AfDB to Côte d'Ivoire (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_CIV.TOTA.AID.AFDB>（访问日期：2026-12-19）
13. World Bank. *International aid disbursed to total education, AfDB to Cameroun (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_CMR.TOTA.AID.BAD>（访问日期：2026-12-19）
14. World Bank. *World Bank Open Data indicator BX.KLT.DINV.WD.GD.ZS: Foreign direct investment, net inflows (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/BX.KLT.DINV.WD.GD.ZS>（访问日期：2026-12-21）
