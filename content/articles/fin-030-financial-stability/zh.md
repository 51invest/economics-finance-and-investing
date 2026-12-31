---
lang: zh-CN
title: "金融稳定"
slug: financial-stability
summary: "金融稳定指系统在冲击下仍能完成支付、储蓄、借贷与投资，不发生连锁失败；没有波动并不等于稳定。"
---


## 定义

**金融稳定**（financial stability）指金融体系在顺境与逆境中都能向家庭与企业提供支付、储蓄、借贷与投资等关键服务，而不会发生连锁失败[3]。本文把**系统风险**（systemic risk）界定为单个机构或市场故障通过资产负债表、抵押品、共同投资者或支付网络扩散，导致大范围服务中断的风险。稳定不等于没有波动；关键是波动不至于让系统停摆。

## 直觉

一家银行因为贷款亏损而资本不足，储户担心取不到钱，纷纷提款；银行为筹钱折价卖资产，价格下跌又让其他持有同类资产的银行亏损，更多储户开始挤兑。单家机构的问题通过共同资产与信心传导成系统问题。

## 正式表达

### 系统风险

**系统风险**来自规模、关联性、可替代性与共同暴露。一个机构“太大而不能倒”只是其中一种情形；支付系统、清算所、共同基金与抵押品市场也可能成为传导节点。

### 挤兑

**挤兑**（bank run）是储户因担心银行偿付能力而集中提款。银行用短期负债支撑长期资产，天生对挤兑敏感；存款保险、央行流动性支持与资产折价会改变挤兑速度。

### 传染

**传染**（contagion）可以通过直接敞口、共同抵押品、共同投资者、信息不对称与支付中断传播。评估传染要画出网络与共同暴露，而不是只看单家机构的资本比率。

### 杠杆

**杠杆**（leverage）放大资产价格变动对资本的影响。高杠杆机构在压力下被迫卖资产，可能引发折价螺旋；杠杆水平、期限结构与抵押品折扣决定脆弱性。

### 监管资本与宏观审慎

**监管资本**（regulatory capital）要求银行以自有资本吸收损失、降低破产概率[1]；**流动性覆盖率**（liquidity coverage ratio, LCR）要求银行持有足够高质量流动性资产应对短期压力[2]。**宏观审慎**（macroprudential）工具——逆周期资本缓冲、贷款收入比上限与压力测试——针对系统整体，而不是单家机构[4]。

## 适用条件

1. 稳定性评估要区分偿付能力与流动性：资本充足但流动性枯竭的机构仍可能挤兑。
2. 压力测试依赖情景与相关性假设；假设过于温和会低估尾部损失。
3. 宏观审慎工具可能带来顺周期副作用；收紧时机与退出安排要预先设计。
4. 跨境机构的稳定责任分散在母国与东道国；协调失败本身就是风险。

## 例子与计算

假设一家银行资产 100 元、负债 95 元、资本 5 元；资本充足率为 5%。一笔 8 元贷款损失发生后，资产降至 92 元，负债仍为 95 元，资本变为 -3 元。数字为本文教学假设。

| 项目 | 冲击前 | 冲击后 |
| --- | ---: | ---: |
| 资产 | 100 | 92 |
| 负债 | 95 | 95 |
| 资本 | 5 | -3 |
| 资本/资产 | 5% | -3.3% |

一笔相当于资产 8% 的损失，就把 5% 的资本全部吃掉并转为负值。若银行被迫出售资产，折价会进一步压低资本；若存款人同时提款，流动性压力可能先于偿付能力问题爆发。资本与流动性是两道不同的防线。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-fin-030-chain-title fig-fin-030-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-fin-030-chain-title">金融稳定：三段判断链</title>
    <desc id="fig-fin-030-chain-desc">单家机构损失：挤兑、共同资产抛售与杠杆放大；系统传染：损失穿过资产负债表与融资链；资本与流动性防线：微观审慎加宏观审慎共同约束</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">单家机构损失</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">挤兑、共同资产抛售与杠杆放大</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">系统传染</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">损失穿过资产负债表与融资链</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">资本与流动性防线</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">微观审慎加宏观审慎共同约束</text>
  </svg>
  <figcaption>图 1：金融稳定的三段判断链——单家机构损失 → 系统传染 → 资本与流动性防线。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 常见误解

**金融稳定就是市场不波动。** 稳定指系统服务不中断；价格波动是市场正常功能，关键是有没有连锁失败。

**资本充足就等于安全。** 资本吸收损失，流动性应对挤兑；两者缺一不可，且都与资产质量与期限结构有关。

<!-- kp-supplement:start -->
## 知识点精读

### 系统风险

**定义**：系统风险是冲击通过金融机构、市场和基础设施传导、威胁整个金融体系功能的危险。

**机制**：规模、关联、可替代性和复杂性决定机构系统重要性；杠杆、期限错配和共同暴露放大冲击。

**例子**：例如一家大型清算银行失败可能使无数支付和交易无法完成，影响实体经济。

**边界**：系统风险不是单个机构风险之和；相互关联和信心反馈会非线性放大，预警指标也可能滞后。

### 挤兑

**定义**：挤兑是大量存款人或投资者同时提取资金，因担心机构偿付能力而自我实现。

**机制**：挤兑通过折价抛售资产、挤占流动性和传染信心扩散；存款保险、最后贷款人和流动性规则可阻断。

**例子**：例如传言某银行亏损，储户排队取款，银行被迫卖债，损失扩大并引发更多取款。

**边界**：挤兑不限于银行；货币基金、影子银行和稳定币也可能遭遇赎回，保险和救助会带来道德风险。

### 传染

**定义**：传染是风险从一个机构、市场或国家扩散到其他部分，超出直接暴露的范围。

**机制**：传染通过资产负债表、共同资产、信息不对称和信心传播；跨境和衍生品链条会加速。

**例子**：例如一家基金被迫抛售资产，价格下跌使持有同类资产的机构亏损，形成连锁去杠杆。

**边界**：传染不是必然；防火墙、资本缓冲和分散化可限制，但相关性和流动性在压力下会突然上升。

### 杠杆

**定义**：杠杆是用借入资金或衍生品放大资产暴露，收益和损失都按倍数放大。

**机制**：杠杆通过债务、回购、保证金和表外结构形成；抵押品折价和追保会在压力下强制去杠杆。

**例子**：例如自有资金 10 元借 90 元投资 100 元资产，资产跌 10% 就损失全部资本。

**边界**：杠杆不是单纯冒险；适度杠杆提高资本回报和流动性，但顺周期去杠杆会放大系统风险，会计杠杆也可能低估衍生暴露。

### 监管资本与宏观审慎原理

**定义**：监管资本是监管要求银行持有的损失吸收能力；宏观审慎政策用资本缓冲、贷款价值比和流动性工具抑制系统风险。

**机制**：资本按风险加权计量，逆周期缓冲在繁荣时积累、压力时释放；宏观审慎关注整体信贷和资产价格。

**例子**：例如房市过热时提高贷款价值比和逆周期资本缓冲，降低杠杆和泡沫风险。

**边界**：监管不是越严越好；风险权重、模型和跨境协调可能失效，资本要求也可能把风险挤到影子银行。
### 数据与制度核对：金融稳定

把“金融稳定”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“系统风险”时尤其要写明基期和折算方法。

第三是制度边界。挤兑在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：金融稳定

学习“金融稳定”最容易停在定义。真正要练的是把它和“系统风险”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“挤兑”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，金融稳定的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，系统风险的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“金融稳定”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“系统风险”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：系统风险、挤兑、传染

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 系统风险 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 挤兑 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 传染 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（FIN-M17）

本模块登记了 5 个知识点：系统风险、挤兑、传染、杠杆、监管资本与宏观审慎原理。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 系统风险（关联主文：FIN-030、FIN-038、FIN-050）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 挤兑（关联主文：FIN-030、FIN-038、FIN-050）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 传染（关联主文：FIN-030、FIN-038、FIN-050）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 杠杆（关联主文：FIN-030、FIN-038、FIN-050）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 监管资本与宏观审慎原理（关联主文：FIN-030、FIN-038、FIN-050）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。


### 知识点互查记录（FIN-M17）

复核本模块时，建议按“概念界定、机制链条、边界条件、例子复算、来源核对”五个环节逐项留痕：第1项围绕“系统风险”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第2项围绕“挤兑”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第3项围绕“传染”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第4项围绕“杠杆”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第5项围绕“监管资本与宏观审慎原理”记录其定义出处、与相邻知识点的联系以及一个可复算例子；并把关联主文（FIN-030、FIN-038、FIN-050、FIN-030、FIN-038、FIN-050）中的同一表述相互对照。若发现口径不一致，应标明差异来自时间范围、样本对象还是指标定义，再决定修改正文还是收窄结论；复核完成后保留记录，供下一次更新按同一路径复查。

## 关联

- 继续读：2022 英国 LDI 危机：保证金螺旋与养老金（FIN-058）、存款保险、挤兑与最后贷款人：协调失败、道德风险与处置（FIN-068）、影子银行与非银行杠杆：期限错配与监管边界（FIN-090）。
| 知识 ID | 标题 | 关系 |
| --- | --- | --- |
| FIN-006 | 准备金与流动性 | 先修 |
| FIN-003 | 银行资产负债表 | 建议阅读 |
| FIN-013 | 风险溢价 | 建议阅读 |
| FIN-024 | 公司治理与利益冲突 | 建议阅读 |
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">金融稳定：机制链</title>
    <desc id="fig-batch-chain-desc">金融稳定 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">金融稳定：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">金融稳定指系统在冲击</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">下仍能完成支付、储蓄…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金融稳定指系统在冲</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">击下仍能完成支付、</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">储蓄、借贷与投资，</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">不发生连锁失败；没</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">有波动并不等于稳定…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：金融稳定（finan</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">cial stability）指…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：金融稳定（fin</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ancial stability</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">）指金融体系在顺境</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与逆境中都能向家庭</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与企业提供支付、储…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设一家银行资产</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">100 元、负债 95…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设一家银行资产</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">100 元、负债 95</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元、资本 5</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元；资本充足率为</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">5%。一笔 8…</text>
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
  <figcaption>图 2：金融稳定的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">金融稳定：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">金融稳定：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">稳定性评估要区分偿付能力与流动性</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">：资本充足但流动性枯竭的机构仍可</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">能挤兑。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金融稳定就是市场不波动。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：金融稳定的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">金融稳定：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">金融稳定：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金融稳定指系统在冲击下仍</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">能完成支付、储蓄、借贷与…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">稳定性评估要区分偿付能力</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与流动性：资本充足但流动…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金融稳定就是市场不波动。</text>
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
  <figcaption>图 4：金融稳定的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-030-zh-key-num-5-title fin-030-zh-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-030-zh-key-num-5-title">《金融稳定》关键数字核对算例</title>
    <desc id="fin-030-zh-key-num-5-desc">数值取自正文与图注，供复算与口径核对；教学算例，不是官方统计。 图中列出：5%、-3.3%、8%。</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">《金融稳定》关键数字核对算例</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">从正文与图注抽取的共享数值 · 单位见卡片</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值一</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">5%</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">。一笔 8 元贷款损失发生</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit">后，资产降至 92 元，负</text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值二</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">-3.3%</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">3% 一笔相当于资产 8%</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit"> 的损失，就把 5% 的资</text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值三</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">8%</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">损失，就把 5% 的资本全</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit">部吃掉并转为负值。若银行被</text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">复算提示：先确认单位、分母与基期，再按正文算例重算。</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">来源：本文正文与图注；假设：按文中口径；教学算例，非官方统计。</text>
  </svg>
  <figcaption>图 5：《金融稳定》关键数字核对算例。数值取自本文正文与图注，单位见图内标注（百分比、货币单位或指数点）；教学算例，不是官方统计，来源：本文正文与图注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-030-privcredit-6-zh-t wbf-fin-030-privcredit-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-030-privcredit-6-zh-t">私人部门国内信贷占 GDP 比重（2001—2023）</title>
<desc id="wbf-fin-030-privcredit-6-zh-d">世界银行私人部门国内信贷占 GDP 比重年度序列；2001—2023 年五国完整年度观测，共 23 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,148.1 59.3,142.2 76.5,135.6 93.8,141.4 111.1,146.8 128.4,149.1 145.6,151.9 162.9,155.1 180.2,136.9 197.5,135.2 214.7,137.9 232.0,133.2 249.3,128.9 266.5,124.2 283.8,114.3 301.1,111.3 318.4,112.2 335.6,109.8 352.9,103.9 370.2,89.9 387.5,94.5 404.7,87.6 422.0,81.1"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,96.7 59.3,103.7 76.5,91.3 93.8,85.1 111.1,82.0 128.4,74.0 145.6,67.3 162.9,84.9 180.2,82.9 197.5,87.5 214.7,93.7 232.0,92.9 249.3,85.7 266.5,85.1 283.8,86.1 301.1,83.9 318.4,77.4 335.6,86.6 352.9,76.9 370.2,58.2 387.5,56.7 404.7,83.2 422.0,79.9"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,91.1 59.3,93.0 76.5,92.9 93.8,98.1 111.1,97.9 128.4,99.4 145.6,104.4 162.9,106.2 180.2,100.2 197.5,106.9 214.7,107.5 232.0,107.4 249.3,104.6 266.5,105.0 283.8,106.2 301.1,105.2 318.4,101.2 335.6,102.1 352.9,95.6 370.2,81.3 387.5,82.5 404.7,83.7 422.0,83.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,146.1 59.3,147.0 76.5,148.3 93.8,151.2 111.1,152.3 128.4,155.1 145.6,159.1 162.9,159.2 180.2,158.0 197.5,166.4 214.7,169.3 232.0,170.2 249.3,171.5 266.5,173.9 283.8,174.9 301.1,175.5 318.4,175.5 335.6,175.1 352.9,174.0 370.2,169.3 387.5,170.3 404.7,171.4 422.0,174.8"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,214.2 59.3,213.7 76.5,215.3 93.8,213.9 111.1,211.9 128.4,208.9 145.6,204.5 162.9,200.3 180.2,198.9 197.5,194.5 214.7,190.1 232.0,186.4 249.3,185.0 266.5,183.5 283.8,182.9 301.1,186.7 318.4,189.0 335.6,188.4 352.9,186.2 370.2,181.3 387.5,181.2 404.7,179.7 422.0,179.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">234.4 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">12.4 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2001</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">巴西</text>
</svg>
  <figcaption>图 6：私人部门国内信贷占 GDP 比重（2001—2023）。单位：% GDP；样本：2001—2023 年5国完整年度序列，共 23 个年度观测（中国、美国、日本、德国、巴西）；数据来源：World Bank Open Data（FS.AST.PRVT.GD.ZS），见来源[12]；可复算数据表：docs/data-verification/wb-fin-030-privcredit.csv。</figcaption>
</figure>

## 练习

1. 概念辨别：区分偿付能力风险与流动性风险，各举一个触发情形。
2. 计算或推理：在上例中，若损失为 3 元，资本与资本充足率变为多少？
3. 适用条件：说明宏观审慎工具在什么时点收紧可能加剧顺周期下行。
4. 结合《金融稳定》：**边界检查。** 列出两个会让本文结论失效的条件，并说明你会用什么数据发现它们。
5. 结合《金融稳定》：**比较阅读。** 与同模块的另外一篇主文相比，本文多回答了哪个问题、少回答了哪个？
6. 结合《金融稳定》：**决策场景。** 给一个你熟悉的真实场景，写出做决定前必须核对的三项数据和一项反例。
7. **概念复述。** 用不超过三句话解释“金融稳定”，并举一个它不适用的小例子。
8. **机制链。** 把“金融稳定”到“系统风险”的传导写成三步，指出哪一步最依赖未言明的假设。
9. 结合《金融稳定》：**来源对比。** 比较来源[1]《Basel III: international regulatory framework for banks》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
10. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《金融稳定》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
11. **来源复核（高阶）。** 在《金融稳定》中，核心来源[1]《Basel III: international regulatory framework for banks》（Bank for International Settlements）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：| FIN-006 | 准备金与流动性 | 先修 |。请结合《金融稳定》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 Bank for International Settlements 的《Basel III: international regulatory framework for banks》（https://www.bis.org/bcbs/basel3.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：| FIN-006 | 准备金与流动性 | 先修 |。结合本文的核心内容：金融稳定（financial stability）指金融体系在顺境与逆境中都能向家庭与企业提供支付、储蓄、借贷与投资等关键服务，而不会发生连锁失败[3]。 作答时还应写出边界或反例：稳定性评估要区分偿付能力与流动性：资本充足但流动性枯竭的机构仍可能挤兑。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-030-01"></div>

<div data-photo="PH-FIN-030-02"></div>

<div data-photo="PH-FIN-030-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Bank for International Settlements | Basel III 对银行提出最低资本标准，并要求银行相对于表内与表外活动维持稳定的资金来源。 |
| [2] Bank for International Settlements | 流动性覆盖率要求银行持有足够无负担高质量流动资产，以覆盖 30 天压力情景下的净现金流出，提升短期流动性韧性。 |
| [3] Bank of England | 金融稳定指金融体系在顺境与逆境中都能向家庭与企业提供关键服务；人们用金融体系支付、储蓄、借贷与投资；金融政策委员会识别、监测并采取行动降低系统性风险。 |
| [4] Bank of England | 金融政策委员会按季设定英国逆周期资本缓冲率，在风险累积时提高、在压力时释放；对英国银行业开展年度压力测试；并保留按揭市场的贷款收入比等宏观审慎措施。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“CPIA financial sector rating (1=low to 6=high)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to basic education, World Bank to Albania (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, World Bank (IDA) to Djibouti (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid to basic education executed by World Bank (GPE funds) in Madagascar (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to basic education, World Bank to Laos (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国金融深化程度的差异；信贷规模不等于金融稳定或信贷配置效率，需结合杠杆与资产质量解读。 |

## 来源

1. Basel Committee on Banking Supervision, Bank for International Settlements. *Basel III: international regulatory framework for banks*. Bank for International Settlements. https://www.bis.org/bcbs/basel3.htm（访问日期：2026-10-30）
2. Basel Committee on Banking Supervision, Bank for International Settlements. *Basel III: The Liquidity Coverage Ratio and liquidity risk monitoring tools*. Bank for International Settlements. https://www.bis.org/publ/bcbs238.htm（访问日期：2026-10-30）
3. Bank of England. *Financial stability*. Bank of England. https://www.bankofengland.co.uk/financial-stability（访问日期：2026-11-21）
4. Bank of England. *The Financial Policy Committee’s medium-term priorities (2023–2026)*. Bank of England. https://www.bankofengland.co.uk/about/people/financial-policy-committee/priorities（访问日期：2026-11-21）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *CPIA financial sector rating (1=low to 6=high) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.FINS.XQ>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to basic education, World Bank to Albania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_ALB.BAS.AID.WB>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, World Bank (IDA) to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_DJI.BAS.AID.WB>（访问日期：2026-12-19）
10. World Bank. *International aid to basic education executed by World Bank (GPE funds) in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_MDG.BAS.AID.WB>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to basic education, World Bank to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.10_LAO.BAS.AID.WB>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator FS.AST.PRVT.GD.ZS: Domestic credit to private sector (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/FS.AST.PRVT.GD.ZS>（访问日期：2026-12-21）
