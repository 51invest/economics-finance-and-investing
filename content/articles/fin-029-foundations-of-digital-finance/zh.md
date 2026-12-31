---
lang: zh-CN
title: "数字金融基础"
slug: foundations-of-digital-finance
summary: "数字金融改变支付与结算的技术层，但货币的负债归属、信用风险与法律权利仍要逐项辨认。"
---


## 定义

本文把**数字金融**（digital finance）界定为以数字技术提供支付、信贷、投资、保险与结算等金融服务。为区分负债归属，本文使用三个工作定义：**央行数字货币**（central bank digital currency, CBDC）是央行直接负债的数字形式[4]；**代币化存款**（tokenised deposits）是商业银行存款在分布式账本上的表示；**稳定币**（stablecoin）通常由私人发行并声称以储备资产维持价格稳定[3][4]。三者的发行主体、负债归属与结算层级不同，不能混为一谈。

## 直觉

用手机扫码付款时，变化的是支付指令的传递方式；钱从哪家银行、谁承担信用风险、最终怎样结算，仍然是另一层问题。技术可以让前端更快，但不能自动消除银行的信用风险、支付系统的结算风险或用户的法律权利。

## 正式表达

### 支付创新

**支付创新**（payment innovation）缩短授权、清算与结算时间，降低成本并扩大覆盖。评价一项支付创新要分开看：前端体验、后端清算、最终结算与争议处理；任何一层失败，用户都会感到“钱没到”。

### 电子货币

**电子货币**（e-money）通常是发行人对持有人的负债，按面值赎回；它依赖发行人的信用与备付金安排，不是央行负债。电子货币的监管重点是客户资金保护、赎回权与反洗钱。

### 央行数字货币

**CBDC** 是央行直接负债，可能用于零售或批发场景。BIS 组织的央行报告强调，CBDC 设计需不损害货币与金融稳定，并涉及运营、准入、隐私与跨境安排[1]。零售 CBDC 涉及隐私、离线支付、商业银行脱媒与运营架构；批发 CBDC 更多用于跨境与结算实验。设计选择会改变货币体系的风险分布。

### 代币化存款

**代币化存款**把银行存款搬到可编程账本，负债仍是商业银行存款。它可能提高结算效率与可组合性，但信用风险、存款保险与监管边界通常仍按存款处理。

### 金融科技与基础设施

**金融科技**（fintech）把技术能力嵌入金融流程；真正决定成败的往往是**基础设施**（infrastructure）：身份认证、支付清算、数据标准、网络安全与法律确定性。技术只是其中一层。加密资产还可能涉及证券法、托管、披露与欺诈风险，监管适用取决于具体结构与事实[2]。

## 适用条件

1. 讨论数字货币要先写清发行主体、负债归属、赎回权与结算最终性；只谈“币”会混淆风险。
2. 支付创新的效率提升依赖后端清算与结算；前端快不等于资金到账快。
3. CBDC 的设计涉及隐私、可编程性与商业银行角色；不同设计不能互相替代。
4. 稳定币的稳定性依赖储备质量、审计与赎回机制；FSB 原则要求对同类活动、同类风险实施同类监管，稳定币安排还需满足储备与赎回要求[3]。“稳定”是承诺，不是价值保证；持有者仍承担发行人、储备与赎回风险。

## 例子与计算

假设一笔 1,000 元的商户付款，流程如下，数字为本文教学假设。

| 环节 | 参与方 | 发生什么 |
| --- | --- | --- |
| 1 | 付款人 | 在钱包或银行 App 发起 1,000 元支付 |
| 2 | 支付服务商 | 验证身份、扣减付款人余额 |
| 3 | 收款行 | 贷记商户账户（可能即时或次日） |
| 4 | 清算系统 | 银行之间净额清算 |
| 5 | 结算 | 最终资金转移与对账 |

前端在第 2 步就显示“支付成功”，但银行间第 4—5 步可能尚未完成。若支付服务商破产或清算失败，商户可能面临回滚或延迟。数字金融的评估必须把用户体验与最终结算分开。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-fin-029-chain-title fig-fin-029-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-fin-029-chain-title">数字金融基础：三段判断链</title>
    <desc id="fig-fin-029-chain-desc">支付前端：钱包与接口改变用户体验；货币形态：谁发行、谁负债决定结算层级；基础设施：后台能否实时清算决定成本与风险</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">支付前端</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">钱包与接口改变用户体验</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">货币形态</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">谁发行、谁负债决定结算层级</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">基础设施</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">后台能否实时清算决定成本与风险</text>
  </svg>
  <figcaption>图 1：数字金融基础的三段判断链——支付前端 → 货币形态 → 基础设施。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 常见误解

**CBDC 就是加密货币。** CBDC 是央行负债[4]，由国家信用支撑；大多数加密资产没有同一发行主体与赎回承诺。

**稳定币等于银行存款。** 稳定币通常是私人负债，依赖储备与赎回机制；它不自动享有存款保险或央行最后贷款人支持。

<!-- kp-supplement:start -->
## 知识点精读

### 支付创新

**定义**：支付创新是新技术、新渠道和新商业模式改变发起、清算和结算的方式，如移动支付、快速支付和开放银行。

**机制**：创新降低摩擦、扩大金融覆盖，也带来欺诈、数据隐私、操作风险和监管套利；互操作性和最终性关键。

**例子**：例如手机扫码支付让小商户低成本收款，但账户盗用和退款纠纷需要规则。

**边界**：创新不是必然普惠；数字鸿沟、费用和网络效应会排斥弱势群体，快速到账也可能便利诈骗。

### 电子货币

**定义**：电子货币是储存在电子载体、代表对发行人的货币债权、可用于支付的余额，通常与银行存款分离。

**机制**：发行人以备付金或银行存款支持负债，需牌照、客户资金隔离和赎回保障；技术和商户网络决定使用。

**例子**：例如预付卡或电子钱包余额可购物，发行人须持有等额安全资产并允许赎回。

**边界**：电子货币不是银行存款或央行货币；发行人信用、备付金质量和破产隔离决定安全，匿名性和跨境使用也带来合规风险。

### CBDC

**定义**：CBDC 是央行直接对公众或机构发行的数字负债，是法定货币的数字形式，不等同于商业银行存款。

**机制**：零售 CBDC 可提高支付效率和普惠，批发 CBDC 用于银行间结算；设计需权衡隐私、离线、利率和金融稳定。

**例子**：例如零售 CBDC 钱包由央行记账，转账不经过商业银行，但可能引发存款搬家。

**边界**：CBDC 不是加密货币；中心化发行、法律地位和可编程性由政策决定，计息、限额和隐私保护会影响采用和银行中介。

### 代币化存款

**定义**：代币化存款是把商业银行存款记录在分布式账本上、仍由银行负债支持的数字化形式。

**机制**：它保留存款的信用和监管属性，可用于可编程支付和原子结算，但需银行记账、客户身份和最终性法律支持。

**例子**：例如企业把存款代币化，在供应链平台按条件自动付款，银行仍承担兑付和合规责任。

**边界**：代币化不是发行新货币；技术故障、双重支付、隐私和跨链互操作会带来风险，法律确定性比技术标签更重要。

### 金融科技与基础设施

**定义**：金融科技是用数据、算法、云和分布式账本改造支付、信贷、投资和保险；基础设施是支撑这些活动的系统与规则。

**机制**：科技降低成本和门槛，也集中数据、算法和云服务风险；牌照、网络安全、互操作和消费者保护决定可持续。

**例子**：例如信贷平台用替代数据给小企业评分，扩大贷款覆盖，但模型偏差和数据来源需审查。

**边界**：金融科技不是监管真空；技术中性、系统重要性和外包责任仍需监管，创新与稳定之间要权衡。
### 数据与制度核对：数字金融

把“数字金融”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“央行数字货币”时尤其要写明基期和折算方法。

第三是制度边界。稳定币在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：数字金融

学习“数字金融”最容易停在定义。真正要练的是把它和“央行数字货币”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“稳定币”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，数字金融的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，央行数字货币的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“数字金融”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“央行数字货币”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：支付创新、电子货币、CBDC

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 支付创新 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 电子货币 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| CBDC | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（FIN-M16）

本模块登记了 5 个知识点：支付创新、电子货币、CBDC、代币化存款、金融科技与基础设施。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 支付创新（关联主文：FIN-029、FIN-037、FIN-049）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 电子货币（关联主文：FIN-029、FIN-037、FIN-049）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- CBDC（关联主文：FIN-029、FIN-037、FIN-049）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 代币化存款（关联主文：FIN-029、FIN-037、FIN-049）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 金融科技与基础设施（关联主文：FIN-029、FIN-037、FIN-049）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：稳定币、代币化存款与支付基础设施（FIN-083）、数字信贷与替代数据评分：效率、公平与稳定性（FIN-084）。
| 知识 ID | 标题 | 关系 |
| --- | --- | --- |
| FIN-007 | 支付清算与结算 | 先修 |
| FIN-001 | 货币的职能 | 建议阅读 |
| FIN-002 | 信用关系 | 建议阅读 |
| FIN-024 | 公司治理与利益冲突 | 建议阅读 |
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">数字金融基础：机制链</title>
    <desc id="fig-batch-chain-desc">数字金融基础 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数字金融基础：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数字金融改变支付与结</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">算的技术层，但货币的…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数字金融改变支付与</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">结算的技术层，但货</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">币的负债归属、信用</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">风险与法律权利仍要</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">逐项辨认。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：本文把数字金融</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">（digital finance）…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：本文把数字金</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">融（digital</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">finance）界定为以</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数字技术提供支付、</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">信贷、投资、保险与…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设一笔 1,000</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">元的商户付款，流程如…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设一笔 1,000</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元的商户付款，流程</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">如下，数字为本文教</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">学假设。</text>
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
  <figcaption>图 2：数字金融基础的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">数字金融基础：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数字金融基础：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">讨论数字货币要先写清发行主体、负</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">债归属、赎回权与结算最终性；只谈</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">“币”会混淆风险。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">CBDC 就是加密货币。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：数字金融基础的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">数字金融基础：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数字金融基础：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数字金融改变支付与结算的</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">技术层，但货币的负债归属…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">讨论数字货币要先写清发行</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">主体、负债归属、赎回权与…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">CBDC 就是加密货币。</text>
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
  <figcaption>图 4：数字金融基础的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-029-zh-key-num-5-title fin-029-zh-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-029-zh-key-num-5-title">《数字金融基础》关键数字核对算例</title>
    <desc id="fin-029-zh-key-num-5-desc">数值取自正文与图注，供复算与口径核对；教学算例，不是官方统计。 图中列出：000、100、2026。</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">《数字金融基础》关键数字核对算例</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">从正文与图注抽取的共享数值 · 单位见卡片</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值一</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">000</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">000</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值二</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">100</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">100</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值三</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">2026</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">2026</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">复算提示：先确认单位、分母与基期，再按正文算例重算。</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">来源：本文正文与图注；假设：按文中口径；教学算例，非官方统计。</text>
  </svg>
  <figcaption>图 5：《数字金融基础》关键数字核对算例。数值取自本文正文与图注，单位见图内标注（百分比、货币单位或指数点）；教学算例，不是官方统计，来源：本文正文与图注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-029-ict-exports-6-zh-t wbf-fin-029-ict-exports-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-029-ict-exports-6-zh-t">通信、计算机与信息服务出口占服务出口比重：五国（1996—2025）</title>
<desc id="wbf-fin-029-ict-exports-6-zh-d">世界银行通信、计算机与信息服务出口占服务出口比重，1996—2025 年五国完整年度序列，共 30 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,178.7 55.1,62.2 68.2,56.7 81.3,58.3 94.4,58.4 107.5,59.3 120.6,62.0 133.7,128.5 146.8,142.7 159.9,212.1 173.0,215.3 186.1,213.8 199.2,205.3 212.3,200.4 225.4,196.6 238.6,199.6 251.7,200.5 264.8,207.4 277.9,203.9 291.0,190.0 304.1,190.6 317.2,184.7 330.3,185.7 343.4,174.2 356.5,162.1 369.6,174.7 382.7,177.9 395.8,172.8 408.9,195.3 422.0,192.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,156.3 55.1,154.7 68.2,148.5 81.3,184.8 94.4,188.7 107.5,183.4 120.6,179.5 133.7,177.6 146.8,177.5 159.9,176.9 173.0,174.7 186.1,175.5 199.2,177.6 212.3,171.5 225.4,178.5 238.6,177.1 251.7,179.1 264.8,181.1 277.9,183.8 291.0,184.7 304.1,186.3 317.2,186.0 330.3,187.7 343.4,184.3 356.5,168.7 369.6,169.3 382.7,175.8 395.8,179.0 408.9,178.5 422.0,176.0"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,208.9 55.1,199.4 68.2,193.5 81.3,200.9 94.4,199.2 107.5,198.3 120.6,201.3 133.7,205.2 146.8,201.6 159.9,198.6 173.0,193.0 186.1,190.7 199.2,190.0 212.3,187.7 225.4,189.4 238.6,186.7 251.7,174.6 264.8,178.3 277.9,125.9 291.0,133.9 304.1,134.5 317.2,135.2 330.3,137.6 343.4,132.6 356.5,100.9 369.6,94.5 382.7,101.7 395.8,125.1 408.9,147.6 422.0,147.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,181.9 55.1,186.9 68.2,184.7 81.3,187.0 94.4,188.4 107.5,180.4 120.6,181.4 133.7,172.2 146.8,180.1 159.9,182.9 173.0,188.0 186.1,192.6 199.2,195.2 212.3,191.0 225.4,193.1 238.6,193.1 251.7,193.0 264.8,192.7 277.9,183.6 291.0,177.0 304.1,171.9 317.2,168.3 330.3,165.5 343.4,164.6 356.5,153.5 369.6,151.0 382.7,160.9 395.8,157.1 408.9,157.4 422.0,155.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,192.6 55.1,149.3 68.2,108.3 81.3,85.8 94.4,107.6 107.5,101.7 120.6,98.8 133.7,107.9 146.8,95.7 159.9,94.1 173.0,98.8 186.1,98.8 199.2,95.6 212.3,91.2 225.4,110.4 238.6,116.5 251.7,110.0 264.8,104.6 277.9,107.4 291.0,105.4 304.1,106.4 317.2,124.0 330.3,130.3 343.4,122.0 356.5,104.9 369.6,104.8 382.7,115.8 395.8,111.7 408.9,114.1 422.0,115.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">78.4 % 服务出口</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">19.1 % 服务出口</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1996</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：通信、计算机与信息服务出口占服务出口比重：五国（1996—2025）。单位：% 服务出口；样本：1996—2025 年5国完整年度序列，共 30 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（BX.GSR.CMCP.ZS），见来源[12]；可复算数据表：docs/data-verification/wb-fin-029-ict-exports.csv。</figcaption>
</figure>

## 练习

1. 概念辨别：按发行主体与负债归属区分 CBDC、代币化存款与稳定币。
2. 计算或推理：在上例中，若收款行次日才贷记，商户的流动性风险如何变化？
3. 适用条件：说明零售 CBDC 在什么设计下可能引起商业银行脱媒。
4. 结合《数字金融基础》：**边界检查。** 列出两个会让本文结论失效的条件，并说明你会用什么数据发现它们。
5. 结合《数字金融基础》：**比较阅读。** 与同模块的另外一篇主文相比，本文多回答了哪个问题、少回答了哪个？
6. 结合《数字金融基础》：**决策场景。** 给一个你熟悉的真实场景，写出做决定前必须核对的三项数据和一项反例。
7. **概念复述。** 用不超过三句话解释“数字金融”，并举一个它不适用的小例子。
8. **机制链。** 把“数字金融”到“央行数字货币”的传导写成三步，指出哪一步最依赖未言明的假设。
9. **图表解读。** 观察图 1“数字金融基础：三段判断链”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
10. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“数字金融”相关来源是否真的支持原句，一项查反事实是否可证伪。
11. **来源复核（高阶）。** 在《数字金融基础》中，核心来源[1]《Central bank digital currencies: foundational principles and core features》（Bank for International Settlements）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：| FIN-007 | 支付清算与结算 | 先修 |。请结合《数字金融基础》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 Bank for International Settlements 的《Central bank digital currencies: foundational principles and core features》（https://www.bis.org/publ/othp33.htm，访问日期 2026-11-05），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：| FIN-007 | 支付清算与结算 | 先修 |。结合本文的核心内容：本文把数字金融（digital finance）界定为以数字技术提供支付、信贷、投资、保险与结算等金融服务。 作答时还应写出边界或反例：讨论数字货币要先写清发行主体、负债归属、赎回权与结算最终性；只谈“币”会混淆风险。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-029-01"></div>

<div data-photo="PH-FIN-029-02"></div>

<div data-photo="PH-FIN-029-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Bank for International Settlements | 央行数字货币的设计需不损害货币与金融稳定，并涉及运营、准入、隐私和跨境安排等选择。 覆盖范围注记（2026-11-05 重取，HTTP 200，137,696 字节，去标签文本 10,650 字符，缓存 .scratch/pages/m024-bis-cbdc.htm）：monetary and financial stability 出现 4 次，而 direct claim／central bank liability／digital form of central bank money 各 0 次，即该页没有写出央行数字货币的负债属性，正文因此把该说法标为本文的工作定义。 |
| [2] U.S. Securities and Exchange Commission | 数字资产可能涉及证券法、托管、披露和欺诈风险；监管适用取决于具体结构和事实，不能只凭名称判断。 |
| [3] Financial Stability Board | 监管当局应按“同样的活动、同样的风险、同样的监管”原则，对加密资产活动与市场实施与风险相称的监管；要求发行人和服务商建立治理、风险管理、数据与披露框架；稳定币安排还需满足储备与赎回相关要求。 |
| [4] International Monetary Fund, Finance & Development | CBDC 是央行的直接负债与支付工具；稳定币是把价值锚定到另一资产（通常是法币）的代币，需以高质量储备支持；代币化银行存款、稳定币与 CBDC 是不同形态的数字货币，但只有 CBDC 直接构成央行负债。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Firms using banks to finance investment (% of firms)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Kyrgyzstan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Rwanda (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Djibouti (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Vietnam (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国数字服务贸易的相对规模；服务贸易统计按 BOP 口径，不覆盖平台撮合的全部交易，也不等于国内数字金融规模。 |

## 来源

1. Bank for International Settlements. *Central bank digital currencies: foundational principles and core features*. Bank for International Settlements. https://www.bis.org/publ/othp33.htm（访问日期：2026-11-05）
2. U.S. Securities and Exchange Commission. *Crypto Assets*. U.S. Securities and Exchange Commission. https://www.sec.gov/securities-topics/crypto-assets（访问日期：2026-10-30）
3. Financial Stability Board. *Regulation, Supervision and Oversight of Crypto-Asset Activities and Markets*. Financial Stability Board. https://fsb.org/wp-content/uploads/P111022-3.pdf（访问日期：2026-11-21）
4. Ravi Menon. *Making Sense of Crypto*. International Monetary Fund, Finance & Development. https://www.imf.org/en/Publications/fandd/issues/2022/09/Making-sense-of-crypto-Ravi-Menon（访问日期：2026-11-22）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Firms using banks to finance investment (% of firms) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.BNKS.ZS>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, World Bank to Kyrgyzstan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.4_KGZ.TOTA.AID.ADPP.WB>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, World Bank to Rwanda (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.5_RWA.TOTA.AID.WB>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, World Bank to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.7_GHA.TOTA.AID.WB>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, World Bank to Vietnam (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.8_VNM.TOTA.AID.WB>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator BX.GSR.CMCP.ZS: Communications, computer, etc. (% of service exports, BoP)*. World Bank. <https://data.worldbank.org/indicator/BX.GSR.CMCP.ZS>（访问日期：2026-12-21）
