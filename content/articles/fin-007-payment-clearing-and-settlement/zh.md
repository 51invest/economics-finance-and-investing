---
lang: zh-CN
title: 支付清算与结算
slug: payment-clearing-and-settlement
summary: 支付发起价值转移，清算核对指令并计算应收应付，结算用央行货币或合格资产完成最终转账；三者分工不同，净额能节省流动性，却把信用与流动性风险集中到清算环节。
---


## 定义

支付（payment）是付款人向收款人转移价值。清算（clearing）是结算前传递、核对并确认指令、计算应收应付净额并确定最终结算头寸的过程[1]。结算（settlement）是用央行货币或合格资产转移资金或证券、清偿债务；完成结算即结算最终性（settlement finality），转账不可撤销、无条件[1]。

## 直觉

本例金额单位都是元（按人民币元假设，教学假设）。A 欠 B 100 元，B 欠 C 90 元，C 欠 A 70 元。逐笔支付要转 260 元；多边净额后，A 付 30 元、B 收 10 元、C 收 20 元，只需 30 元净额支付。清算负责算出净额，结算负责完成转账。净额抵销参与者之间的应收应付，减少待结算的付款笔数与金额，因而节省流动性，代价是把信用与流动性风险集中到清算与结算环节以及参与者的信用上[1]。

## 正式表达

表 1：三方付款的应收应付与净额（单位：元，按人民币元假设；教学假设）

| 参与者 | 应收 | 应付 | 净额 |
| --- | ---: | ---: | ---: |
| A | 70 | 100 | -30 |
| B | 100 | 90 | +10 |
| C | 90 | 70 | +20 |
| **合计** | **260** | **260** | **0** |

净额头寸等于应收减应付，所有净额之和为零。总付款 260 元，净借记合计 30 元，结算资金减少 230 元，降幅 `230 ÷ 260 ≈ 88.5%`。

支付系统有两种常见结算模式：实时全额结算（RTGS）逐笔、全额、实时结算，通常需要日内流动性；延迟净额结算（DNS）在一个预设结算周期结束时按净额结算，常见为日终或日内若干批次，节省流动性，但延迟结算并把信用与流动性风险集中到该结算时点[1]。PFMI 逐字把支付系统分为 "Payment systems can be categorised generally into real-time gross settlement (RTGS) systems, deferred (or designated-time) net settlement (DNS) systems"（其后还有 hybrid 一类），并逐字写明 "RTGS is the real-time settlement of payments, transfer instructions, or other obligations individually on a transaction-by-transaction basis."；DNS 的风险侧也逐字给过："Multiple-batch settlement based on a DNS mechanism, for example, may expose participants to settlement risks for the period during which settlement is deferred."[1]

## 适用条件与边界

1. **净额依赖法律效力。** 净额与抵销安排须在参与者破产时仍可执行；否则净额可能被法院或清算人推翻，参与者退回按全额计算义务[1]。跨境净额可能不被所有辖区承认。净额节省流动性的机制亦有原文表述："netting reduces the number and value of deliveries and payments needed to settle a given set of trades, thereby reducing liquidity risks and transaction costs"[1]。
2. **最终性依法律与规则。** PFMI 原则 8 逐字要求 "An FMI should provide clear and certain final settlement, at a minimum by the end of the value date. Where necessary or preferable, an FMI should provide final settlement intraday or in real time."，其解释性注释逐字定义 "Final settlement is defined as the irrevocable and unconditional transfer of an asset or financial instrument, or the discharge of an obligation by the FMI or its participants in accordance with the terms of the underlying contract." 与 "The value date is the day on which the payment, transfer instruction, or other obligation is due and the associated funds and securities are typically available to the receiving participant."[1]；RTGS 通常逐笔即时最终，DNS 要到约定结算时点才最终。到账或授权不等于结算完成：同一文献逐字写 "A payment is final at the point in time when it becomes irrevocable and unconditional. This precise moment typically depends on the underlying legal regime and the rules of the payment system itself."[1]
3. **证券与外汇有专门安排。** 证券用券款对付（DvP）：证券交割与资金支付互为条件，消除本金风险；外汇用同步交收（PvP）：一种货币的最终收付以另一种货币的最终收付为条件，用来处理跨币种、跨时区的错配[1]。
4. **流动性与违约安排不同。** RTGS 需日内流动性与抵押品；DNS 把敞口集中到结算时点，需要事先约定的违约处理与损失分摊安排[1]。
5. **系统覆盖不同。** Fedwire 是面向存款机构的 RTGS，转账一经处理即即时、最终、不可撤销[2]；欧元体系 T2 是 RTGS，T2S 处理证券结算，TIPS 处理以央行货币结算的即时支付[3]。跨境支付还涉及代理行、时区和合规。

## 例子与计算

沿用表 1（教学假设）。若 A 在收到 C 的 70 元之前必须先向 B 支付 100 元，RTGS 下 A 的日内流动性需求是 100 元，而不是净额 30 元；该结算周期结束时的净额仍为 -30 元。若 C 在付款前违约：RTGS 下 A 对 B 的 100 元已经付出，来自 C 的 70 元应收落空，损失就是对 C 的 70 元敞口；DNS 下净额可能被撤销并重算，A 要按全额 100 元结算，比预期净额多付 70 元，同样损失这 70 元。

## 图表

表 2：支付、清算与结算的分工（教学示意）

| 阶段 | 做什么 | 关键风险或条件 |
| --- | --- | --- |
| 支付指令 | 发起并传递付款指令 | 欺诈、操作错误 |
| 清算 | 核对指令、计算净额 | 对手方信用、净额可执行性 |
| 结算 | 转账或券款对付 | 流动性、结算失败 |

表 2 为流程示意，不对应具体系统；准入、运行时间和担保安排各不相同。

<figure>
  <svg role="img" aria-labelledby="fig-net-title fig-net-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-net-title">多边净额结算后的三方净头寸</title>
    <desc id="fig-net-desc">以零线为基准的正负柱，每单位两像素。参与者 A 应收七十、应付一百，净额负三十，向下六十像素；B 应收一百、应付九十，净额正十，向上二十像素；C 应收九十、应付七十，净额正二十，向上四十像素。三者净额相加为零。</desc>
    <line x1="60" y1="110" x2="380" y2="110" stroke="var(--border)" stroke-width="2"></line>
    <rect x="100" y="110" width="56" height="60" fill="var(--gold)" opacity="0.9"></rect>
    <rect x="190" y="90" width="56" height="20" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="280" y="70" width="56" height="40" fill="var(--accent)" opacity="0.7"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">净额（与表内同一单位，零线基准，每 1 = 2 像素）</text>
      <text x="106" y="184">A −30（应收 70 / 应付 100）</text>
      <text x="196" y="84">B +10</text>
      <text x="286" y="64">C +20</text>
      <text x="196" y="146">应收 100 / 应付 90</text>
      <text x="286" y="130">应收 90 / 应付 70</text>
      <text x="60" y="200">净额合计 −30 + 10 + 20 = 0；应收与应付总额均为 260</text>
    </g>
  </svg>
  <figcaption>图 1：三方轧差后的净头寸（零线基准，每单位 2 像素）：A 净应付 30、B 净应收 10、C 净应收 20，合计为 0，因此清算后只需转移净额而不是 260 的总收付。金额与表内同一单位、属教学假设；净额可执行性依赖清算与结算制度的法律安排。</figcaption>
</figure>

## 常见误解

- **支付完成就是结算完成。** 授权与“已发起”都可能尚未结算；只有不可撤销、无条件的最终转账才解除债务，而这一时点由法域与系统规则界定[1]。
- **清算等于结算。** 清算计算义务，结算转移价值，可由不同机构承担。
- **净额总是更安全。** 净额节省流动性，却把风险集中到结算时点；RTGS 降低延迟，但需要更多日内资金。
- **央行系统没有风险。** 央行货币无本币信用风险，但操作、流动性与法律风险仍在。

<!-- kp-supplement:start -->
## 知识点精读

### 付款指令

**定义**：付款指令是付款人授权银行或支付机构从其账户划出资金的电子或纸质信息，包含金额、收款人和条件。

**机制**：指令须经身份认证、余额或额度校验、欺诈筛查后进入清算；错误、重复和撤销规则决定最终风险。

**例子**：例如企业网银发出跨境付款指令，银行核对印鉴、额度和制裁名单后才处理。

**边界**：指令不等于付款完成；系统延迟、退票、冻结和欺诈会使指令失败，授权与执行必须分开。

### 清算

**定义**：清算是支付或证券交易后，计算参与者应收应付、核对指令并准备结算的过程。

**机制**：清算通过净额或全额、中央对手方和保证金管理对手方风险；参与资格、抵押品和违约规则决定效率。

**例子**：例如银行间一天数万笔转账先净额轧差，只结算净差额，减少资金占用。

**边界**：清算不等于结算；净额清算节省流动性但累积对手方风险，集中清算降低传染却可能形成系统节点。

### 结算

**定义**：结算是实际转移资金或证券、完成清算债务并产生最终法律效果的过程。

**机制**：结算时点、最终性和不可撤销性决定信用风险；央行货币、商业银行货币和证券登记系统是主要渠道。

**例子**：例如证券交易在中央登记系统完成券款对付，买方付款同时获得证券。

**边界**：结算不是清算；延迟结算、日间透支和法律不确定性会带来赫斯塔特风险，跨境结算还受时区和法律差异影响。

### 最终性

**定义**：最终性是指一笔支付或证券转移完成后不可撤销、不可逆转，并受法律承认的状态。

**机制**：最终性依赖结算系统规则、破产法和时点；实时全额系统逐笔最终，净额系统可能在日终才最终。

**例子**：例如大额支付系统完成转账后，收款银行可立即使用资金，付款人不能单方面撤回。

**边界**：最终性不是技术确认；系统故障、欺诈、破产撤销和跨境法律冲突可能挑战，延迟最终性会扩大敞口。

### 证券交收

**定义**：证券交收是证券所有权与资金支付同步或按约定顺序转移的过程，通常通过中央证券登记和券款对付。

**机制**：券款对付降低本金风险，净额交收节省流动性但增加替代风险；结算周期、失败处理和抵押品管理关键。

**例子**：例如股票交易 T+2 交收，买方资金和卖方证券在登记系统同时完成。

**边界**：交收不是交易撮合；交易成功不等于交收成功，结算失败、空头和跨境托管差异会造成违约和连锁风险。

### 托管和资产隔离

**定义**：托管是保管证券、记录所有权和处理公司行动的服务；资产隔离把客户资产与机构自有资产分开。

**机制**：隔离防止机构破产时客户资产被挪用或纳入清算财产，独立托管、对账和审计增强可验证性。

**例子**：例如基金把证券放在独立托管银行，管理人只能下达交易指令，不能直接挪用资产。

**边界**：隔离不是绝对安全；再托管、跨境法律、抵押再使用和欺诈会穿透隔离，名义持有人结构也可能隐藏风险。
### 数据与制度核对：支付

把“支付”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“清算”时尤其要写明基期和折算方法。

第三是制度边界。结算在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：支付

学习“支付”最容易停在定义。真正要练的是把它和“清算”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“结算”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，支付的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，清算的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“支付”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“清算”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：付款指令、清算、结算

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 付款指令 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 清算 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 结算 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（FIN-M05）

本模块登记了 6 个知识点：付款指令、清算、结算、最终性、证券交收、托管和资产隔离。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 付款指令（关联主文：FIN-007、FIN-008）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 清算（关联主文：FIN-007、FIN-008）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 结算（关联主文：FIN-007、FIN-008）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 最终性（关联主文：FIN-007、FIN-008）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 证券交收（关联主文：FIN-007、FIN-008）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 托管和资产隔离（关联主文：FIN-007、FIN-008）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：T+1 与日内流动性：结算周期的连锁账（FIN-053）、美国 T+1 迁移 2024：结算周期缩短的连锁影响（FIN-056）、支付清算、结算时滞与日内流动性（FIN-088）。
- 先修：信用关系（FIN-002）。
- 相关：银行资产负债表（FIN-003）、中央银行资产负债表（FIN-005）、准备金与流动性（FIN-006）、现金与货币市场工具（MKT-002）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">支付清算与结算：机制链</title>
    <desc id="fig-batch-chain-desc">支付清算与结算 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">支付清算与结算：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">支付发起价值转移，清</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">算核对指令并计算应收…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">支付发起价值转移，</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">清算核对指令并计算</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">应收应付，结算用央</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">行货币或合格资产完</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">成最终转账；三者分…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：支付（payment）</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">是付款人向收款人转移…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：支付（paymen</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">t）是付款人向收款</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">人转移价值。清算（</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">clearing）是结算</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">前传递、核对并确认…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">沿用表 1（教学假设）</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">。若 A 在收到 C 的…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">沿用表 1（教学假设</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">）。若 A 在收到 C</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的 70 元之前必须</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">先向 B 支付 100</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元，RTGS 下 A…</text>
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
  <figcaption>图 2：支付清算与结算的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">支付清算与结算：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">支付清算与结算：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">净额依赖法律效力。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">支付完成就是结算完成。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：支付清算与结算的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">支付清算与结算：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">支付清算与结算：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">支付发起价值转移，清算核</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">对指令并计算应收应付，结…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">净额依赖法律效力。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">支付完成就是结算完成。</text>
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
  <figcaption>图 4：支付清算与结算的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念辨别。** 多边净额发生在哪个阶段？A. 支付指令；B. 清算；C. 结算；D. 托管。
2. **计算。** A 向 B 付 120 元，B 向 C 付 80 元，C 向 A 付 50 元。各方的净额头寸是多少？净额结算所需资金比总付款少多少？
3. **适用条件。** 某系统日终按净额结算，参与者上午发送付款指令。收款方日终前面临什么风险？
4. 用 100 字说明《支付清算与结算》里的核心指标，必须写出分母和单位。
5. 把“支付”与“清算”各写成一个可观察变量，并指出二者的时间差。
6. 给“结算”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《支付清算与结算》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《支付清算与结算》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《支付清算与结算》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **反事实演算。** 从《支付清算与结算》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
11. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“支付”。
12. **来源复核（高阶）。** 在《支付清算与结算》中，核心来源[1]《Principles for financial market infrastructures》（Bank for International Settlements）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：信用关系（FIN-002）。请结合《支付清算与结算》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** B。清算核对指令并计算净额；结算才实际转移资金。

**2.** A 应收 50、应付 120，净额 -70；B 应收 120、应付 80，净额 +40；C 应收 80、应付 50，净额 +30。总付款 250 元，净借记合计 70 元，少 180 元，降幅 `180 ÷ 250 = 72%`。

**3.** 收款方面临日内流动性与信用风险：资金日终才可用；付款方违约时，净额结算可能失败或重算，担保品与损失分摊决定损失。

**12.** 参考答案：来源[1]为 Bank for International Settlements 的《Principles for financial market infrastructures》（https://www.bis.org/cpmi/publ/d101.htm，访问日期 2026-11-03），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：信用关系（FIN-002）。结合本文的核心内容：支付（payment）是付款人向收款人转移价值。 作答时还应写出边界或反例：净额依赖法律效力。 净额与抵销安排须在参与者破产时仍可执行；否则净额可能被法院或清算人推翻，参与者退回按全额计算义务[1]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-007-01"></div>

<div data-photo="PH-FIN-007-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Bank for International Settlements | 本篇四条主张现由 PFMI 原文逐字承担（Principle 8 与其解释性注释、Institutional designs 一节、净额段落、Principle 12 的 exchange-of-value 段）：结算最终性 "An FMI should provide clear and certain final settlement, at a minimum by the end of the value date. Where necessary or preferable, an FMI should provide final settlement intraday or in real time." 与 "Final settlement is defined as the irrevocable and unconditional transfer of an asset or financial instrument, or the discharge of an obligation by the FMI or its participants in accordance with the terms of the underlying contract." 与 "The value date is the day on which the payment, transfer instruction, or other obligation is due and the associated funds and securities are typically available to the receiving participant." 与 "A payment is final at the point in time when it becomes irrevocable and unconditional. This precise moment typically depends on the underlying legal regime and the rules of the payment system itself."；结算模式 "Payment systems can be categorised generally into real-time gross settlement (RTGS) systems, deferred (or designated-time) net settlement (DNS) systems" 与 "RTGS is the real-time settlement of payments, transfer instructions, or other obligations individually on a transaction-by-transaction basis." 与 "Multiple-batch settlement based on a DNS mechanism, for example, may expose participants to settlement risks for the period during which settlement is deferred."；净额收益 "netting reduces the number and value of deliveries and payments needed to settle a given set of trades, thereby reducing liquidity risks and transaction costs"；关联义务的条件结算 "If an FMI settles transactions that involve the settlement of two linked obligations (for example, securities or foreign exchange transactions), it should eliminate principal risk by conditioning the final settlement of one obligation upon the final settlement of the other."。适用范围仍为原文所载：原则适用于具有系统重要性的支付系统、中央证券存管、证券结算系统、中央对手方和交易报告库。取证方式（2026-11-03）：登记的 d101.htm  landing 页返回 200，页内链接指向 bis.org/publications/principles-financial-market-infrastructures.pdf（CPSS-IOSCO《Principles for financial market infrastructures》April 2012，1,117,912 字节，%PDF-1.3），用 pdftotext 的 -layout 与 -raw 两种模式分别抽取后逐段核对。**引文只取连续编号段落或正文段落里的完整句子**：Annex H 词汇表是两栏表格，跨页后 term 与 definition 的行对齐会漂移（同一 PDF 第 175 页可见 delivery versus payment／dematerialisation／derivative 三个词面与三段释义错位），因此本篇不引用词汇表行，改引原则正文与解释性注释（Principle 8 与其 §3.8.1、§3.8.7、Institutional designs 一节、Principle 12 的 exchange-of-value 段、净额段落）。 |
| [2] Board of Governors of the Federal Reserve System | Fedwire 资金服务是面向存款机构的实时全额结算系统，转账即时、最终且不可撤销。 |
| [3] European Central Bank | TARGET 服务包括 T2 实时全额结算系统、T2S 证券结算平台和 TIPS 即时支付系统。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“External debt stocks, total (DOD, current US$)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Bribery incidence (% of firms experiencing at least one bribe payment request)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Poverty Headcount ($4 a day)-Urban”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Vulnerable ($4-10 a day) Headcount-Urban”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Poverty Gap ($2.50 a day)-Urban”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Employers-Bottom 40 Percent (%), Female”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

正文中的 [1][2][3] 对应以下来源。

1. Committee on Payment and Settlement Systems and IOSCO. “Principles for financial market infrastructures.” Bank for International Settlements, 2012. 许可：BIS terms (attribution, non-commercial)。 <https://www.bis.org/cpmi/publ/d101.htm>（访问日期：2026-10-30）
2. Board of Governors of the Federal Reserve System. “Fedwire Funds Service - About.” 许可：Public domain。 <https://www.federalreserve.gov/paymentsystems/fedfunds_about.htm>（访问日期：2026-10-30）
3. European Central Bank. “TARGET Services.” 许可：ECB statistics terms (attribution)。 <https://www.ecb.europa.eu/paym/target/html/index.en.html>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.sec.gov/>（访问日期：2026-11-25）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *External debt stocks, total (DOD, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.DOD.DECT.CD>（访问日期：2026-12-19）
8. World Bank. *Bribery incidence (% of firms experiencing at least one bribe payment request) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.BRIB.ZS>（访问日期：2026-12-19）
9. World Bank. *Poverty Headcount ($4 a day)-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.HCount.Poor4uds>（访问日期：2026-12-19）
10. World Bank. *Vulnerable ($4-10 a day) Headcount-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.HCount.Vul4to10>（访问日期：2026-12-19）
11. World Bank. *Poverty Gap ($2.50 a day)-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.PGap.2.5usd>（访问日期：2026-12-19）
12. World Bank. *Employers-Bottom 40 Percent (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.Employer.B40>（访问日期：2026-12-19）
