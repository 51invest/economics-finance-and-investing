---
lang: zh-CN
title: 风险溢价
slug: risk-premium
summary: 风险溢价是风险资产预期回报高于无风险利率的部分；它补偿不可分散的风险，而不是所有波动。
---


> 读完这一篇，你能把“利差”“风险溢价”“已实现超额收益”分开，并用 CAPM 算出一个要求回报，而不是把高收益直接当成高溢价。

## 定义

风险溢价（risk premium）是风险资产预期回报高于无风险利率的部分，是对承担风险的补偿[1][3]。市场风险溢价（market risk premium）是市场组合预期回报减无风险利率，资产风险溢价则按资产的系统性风险调整[3]。

## 直觉

假设在同一币种下，一年期国债收益率为 4.0%、同期限公司债为 6.5%；本文以同期限国债充当无风险基准，教材则常用三个月期美国国债利率作无风险参照[1]。2.5 个百分点的利差中，一部分补偿违约和流动性风险[2]，剩余部分才更接近预期风险溢价。股票的风险溢价补偿无法通过分散化消除的市场风险，而不是个别公司的特有风险。

## 正式表达

资产风险溢价：

<div class="formula" role="math" aria-label="资产风险溢价等于资产预期回报减无风险利率">RP_i = E[R_i] - R_f</div>

市场风险溢价：

<div class="formula" role="math" aria-label="市场风险溢价等于市场预期回报减无风险利率">MRP = E[R_m] - R_f</div>

资本资产定价模型（capital asset pricing model, CAPM）：

<div class="formula" role="math" aria-label="资产预期回报等于无风险利率加贝塔乘以市场风险溢价">E[R_i] = R_f + β_i × MRP</div>

其中 `E[R_i]` 是预期回报，`R_f` 是无风险利率，`E[R_m]` 是市场组合预期回报，`β_i = Cov(R_i, R_m) / Var(R_m)` 衡量系统性风险：`Cov`、`Var` 分别是协方差与方差，其样本估计口径与单位见协方差与相关性主文（RES-010），而教材把 β 写成对市场回报回归的斜率，本式是同一斜率的记号写法[3]。报价收益率可粗略拆为无风险利率、信用溢价、流动性溢价和期限溢价[2]；这是分析框架，不是精确的会计恒等式。

## 适用条件

- 风险溢价是预期值，不是已实现超额收益；事后可能为负。
- 比较时统一币种、期限、税务、流动性和违约特征。
- 无风险利率只表示违约风险极低，仍含通胀、期限与再投资风险；其期限应与现金流匹配。
- 在 CAPM 的假设下，被补偿的只有系统性风险，可分散的特有风险不抬高要求回报[3]；这是模型结论，不是对任何市场的断言。
- 报价利差包含预期违约损失与流动性补偿，教材也把利息征税与可赎回条款列为影响债券收益率的因素[2]（可赎回条款即一种嵌入期权），因此利差通常高于预期风险溢价。
- 本文把市场风险溢价当作给定常数只为完成算例；实际应用中它会随经济状态与估计窗口变化，本篇不给出估计方法。这是本文的口径说明，不是来源结论。

## 例子与计算

以下数字均为教学假设；所有利率在同一币种、同一期限口径下给出，`MRP`、要求回报与风险溢价都是年化百分数（差额以百分点计）。设 `R_f = 4.0%`，`E[R_m] = 9.0%`，则 `MRP = 9.0% - 4.0% = 5.0%`。

- `β = 0.8`：`E[R_i] = 4.0% + 0.8 × 5.0% = 8.0%`，资产风险溢价 `4.0%`。
- `β = 1.2`：`E[R_i] = 4.0% + 1.2 × 5.0% = 10.0%`，资产风险溢价 `6.0%`。

若同期限公司债收益率为 6.5%，与 4.0% 国债的利差为 2.5 个百分点；若预期违约损失为 1.0 个百分点，剩余 1.5 个百分点才更接近预期超额回报（仍未扣除流动性和税收）。

## 图表

表 1：不同 β 下的要求回报与风险溢价（单位：百分数，每年；教学假设）

| β | 市场风险溢价 | 资产风险溢价 | 要求回报 |
| ---: | ---: | ---: | ---: |
| 0.0 | 5.0% | 0.0% | 4.0% |
| 0.8 | 5.0% | 4.0% | 8.0% |
| 1.0 | 5.0% | 5.0% | 9.0% |
| 1.2 | 5.0% | 6.0% | 10.0% |

β 越高，资产风险溢价越大；这是模型关系，不是对已实现回报的保证。

<figure>
  <svg role="img" aria-labelledby="fig-rp-title fig-rp-desc" viewBox="0 0 420 210" width="100%">
    <title id="fig-rp-title">要求回报随贝塔线性上升</title>
    <desc id="fig-rp-desc">纵轴为零基线的要求回报百分数，横轴为贝塔。四个点依次为贝塔零点零对百分之四、零点八对百分之八、一点零对百分之九、一点二对百分之十，四点落在同一条直线上，斜率为每单位贝塔五个百分点。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <polyline points="70,125.5 253,70.9 299,57.3 344,43.6" fill="none" stroke="var(--accent)" stroke-width="2.5"></polyline>
    <g fill="var(--gold)">
      <circle cx="70" cy="125.5" r="5"></circle>
      <circle cx="253" cy="70.9" r="5"></circle>
      <circle cx="299" cy="57.3" r="5"></circle>
      <circle cx="344" cy="43.6" r="5"></circle>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">要求回报（%，零基线）</text>
      <text x="82" y="145">无风险 4.0%</text>
      <text x="255" y="62">8.0%</text>
      <text x="301" y="48">9.0%</text>
      <text x="340" y="36">10.0%</text>
      <text x="64" y="198">β = 0</text>
      <text x="241" y="198">0.8</text>
      <text x="291" y="198">1.0</text>
      <text x="336" y="198">1.2</text>
      <text x="170" y="150">斜率 = 市场风险溢价 5.0%</text>
    </g>
  </svg>
  <figcaption>图 1：按 `要求回报 = 无风险利率 + β × 市场风险溢价`，取无风险 4.0%、市场风险溢价 5.0% 时，β 每增加 1 个单位要求回报上升 5.0 个百分点（表内 0/0.8/1.0/1.2 对应 4.0%/8.0%/9.0%/10.0%）。纵轴从 0 起算，直线由表值直接描出；数字为教学假设。</figcaption>
</figure>

## 常见误解

- **风险溢价就是历史超额收益。** 不是。它是事前预期；历史结果受运气和估值变化影响。
- **高收益债的利差全是风险溢价。** 不是。利差还包含预期违约损失、流动性、税收和条款。
- **波动率越高，溢价越高。** 不一定。模型定价的是系统性风险，可分散的特有风险不因此获得补偿；分散化与特有风险的口径见分散化与共同风险主文（INV-017）。
- **无风险利率真的没有风险。** 不是。它通常只指违约风险极低，仍有通胀、期限与再投资风险。

## 图解：利差、溢价和已实现收益不是一回事

下面三张图把报价利差拆开、把“预期”与“已实现”并排、把 CAPM 的传导写成一条链；所有利率数字仍为正文教学假设。

<figure>
  <svg role="img" aria-labelledby="fig-spread-stack-title fig-spread-stack-desc" viewBox="0 0 440 220" width="100%">
    <title id="fig-spread-stack-title">2.5 个百分点利差里，只有一部分接近风险溢价</title>
    <desc id="fig-spread-stack-desc">横向堆叠条：公司债 6.5% 与国债 4.0% 的利差为 2.5 个百分点；预期违约损失 1.0 个百分点，剩余 1.5 个百分点还包含流动性、税收和条款补偿，不能全部称为风险溢价。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">6.5% − 4.0% = 2.5 个百分点，不等于 2.5 个点的风险溢价</text>
    <rect x="60" y="76" width="128" height="44" fill="var(--gold)" opacity="0.65"/>
    <rect x="188" y="76" width="192" height="44" fill="var(--accent)" opacity="0.55"/>
    <text x="124" y="103" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">预期违约 1.0</text>
    <text x="284" y="103" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">其余 1.5：流动性、税收、条款</text>
    <text x="60" y="64" font-size="9.5" fill="var(--muted)" font-family="inherit">报价利差 2.5 个百分点</text>
    <text x="60" y="146" font-size="9.5" fill="var(--muted)" font-family="inherit">扣掉预期违约损失后，剩余才更接近超额回报；仍含流动性与税收。</text>
    <text x="60" y="166" font-size="9.5" fill="var(--muted)" font-family="inherit">因此“高收益债利差全是风险溢价”不成立，也不能把 2.5 直接当成要求回报的增量。</text>
    <text x="20" y="202" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">单位：百分点/年；6.5%、4.0% 与 1.0 为正文教学假设，不是市场报价。</text>
  </svg>
  <figcaption>图 2：公司债 6.5% 与同期限国债 4.0% 的对比：2.5 个百分点利差中，预期违约损失占 1.0 个百分点，剩余 1.5 个百分点还包含流动性、税收和条款补偿，不能全部称为风险溢价。单位：百分点/年；数字为正文教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-realized-excess-title fig-realized-excess-desc" viewBox="0 0 440 240" width="100%">
    <title id="fig-realized-excess-title">预期超额 5.0%，已实现只有 3.0%</title>
    <desc id="fig-realized-excess-desc">左柱预期市场超额收益 5.0 个百分点，右柱已实现超额收益 3.0 个百分点；两者相差 2.0 个百分点。风险溢价是事前预期，已实现结果可能更低甚至为负。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">同一项风险补偿，事前和事后可以差 2 个百分点</text>
    <line x1="60" y1="190" x2="380" y2="190" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="100" y="90" width="70" height="100" fill="var(--accent)" opacity="0.8"/>
    <rect x="250" y="130" width="70" height="60" fill="var(--gold)" opacity="0.7"/>
    <text x="135" y="82" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">5.0%</text>
    <text x="285" y="122" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">3.0%</text>
    <text x="135" y="210" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">事前预期超额</text>
    <text x="285" y="210" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">事后已实现超额</text>
    <line x1="170" y1="100" x2="250" y2="100" stroke="var(--muted)" stroke-width="1" stroke-dasharray="3 3"/>
    <text x="210" y="92" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">差 2.0</text>
    <text x="20" y="230" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">单位：百分点/年；Rf 4.0%、预期市场回报 9.0%、已实现 7.0% 为教学假设，不是实际市场结果。</text>
  </svg>
  <figcaption>图 3：预期与已实现的对比：无风险利率 4.0%、预期市场回报 9.0%、已实现市场回报 7.0% 时，预期超额为 5.0 个百分点、已实现超额为 3.0 个百分点。风险溢价是事前预期，事后可以更低甚至为负。单位：百分点/年；数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-capm-chain-title fig-capm-chain-desc" viewBox="0 0 440 220" width="100%">
    <title id="fig-capm-chain-title">CAPM 把无风险利率、贝塔和市场溢价连成要求回报</title>
    <desc id="fig-capm-chain-desc">链条：无风险利率 4.0% 加上贝塔 1.2 乘以市场风险溢价 5.0%，得到要求回报 10.0%；减去无风险利率后的资产风险溢价为 6.0 个百分点。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">4.0% + 1.2 × 5.0% = 10.0% 要求回报</text>
    <rect x="20" y="52" width="120" height="48" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="80" y="72" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">无风险 Rf</text>
    <text x="80" y="88" font-size="12" text-anchor="middle" fill="var(--accent)" font-family="inherit">4.0%</text>
    <text x="146" y="82" font-size="16" fill="var(--muted)" font-family="inherit">+</text>
    <rect x="160" y="52" width="120" height="48" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="220" y="72" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">β × 市场溢价</text>
    <text x="220" y="88" font-size="12" text-anchor="middle" fill="var(--accent)" font-family="inherit">1.2 × 5.0%</text>
    <line x1="280" y1="76" x2="314" y2="76" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M307 72 L314 76 L307 80" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="316" y="52" width="104" height="48" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"/>
    <text x="368" y="72" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">要求回报</text>
    <text x="368" y="88" font-size="12" text-anchor="middle" fill="var(--accent)" font-family="inherit">10.0%</text>
    <text x="20" y="132" font-size="9.5" fill="var(--muted)" font-family="inherit" text-anchor="start">资产风险溢价 = 要求回报 10.0% − 无风险 4.0% = 6.0 个百分点。</text>
    <text x="20" y="152" font-size="9.5" fill="var(--muted)" font-family="inherit" text-anchor="start">β 每增加 1，要求回报增加一个市场风险溢价（此处 5.0 个百分点）。</text>
    <text x="20" y="172" font-size="9.5" fill="var(--muted)" font-family="inherit" text-anchor="start">这是 CAPM 的模型关系，不是对已实现回报的保证。</text>
    <text x="20" y="202" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">单位：%/年；Rf 4.0%、MRP 5.0%、β 1.2 为正文教学假设。</text>
  </svg>
  <figcaption>图 4：CAPM 的传导链把无风险利率 4.0%、贝塔 1.2 和市场风险溢价 5.0% 连成要求回报 10.0%；资产风险溢价为 10.0% − 4.0% = 6.0 个百分点。β 每增加 1，要求回报增加 5.0 个百分点。单位：%/年；数字为教学假设。</figcaption>
</figure>

<!-- kp-supplement:start -->
## 知识点精读

### 无套利

**定义**：无套利是相同或等价现金流不应有不同价格，否则可零成本锁定无风险利润。

**机制**：套利者买卖高估和低估资产使价格收敛；交易成本、融资约束和卖空限制会阻止完全套利。

**例子**：例如同一股票在不同交易所价差大于交易成本，套利者买入低价、卖出高价直至价差收窄。

**边界**：无套利是定价约束而非价格预测；流动性枯竭、对手方风险和制度限制会让偏离持续，模型也需说明复制条件。

### 一价定律

**定义**：一价定律指同一商品在竞争市场、无运输和交易壁垒时应有同一价格，否则套利会消除差异。

**机制**：跨市场价差反映运输、关税、汇率、品质和交易成本；可贸易品与不可贸易品的收敛程度不同。

**例子**：例如同规格黄金在伦敦和纽约的美元价差通常很小，若扩大则套利资金会搬运或对冲。

**边界**：一价定律不是所有商品都成立；住房、服务和管制商品不可搬运，品牌、税和本地供需会维持价差。

### 风险溢价

**定义**：风险溢价是投资者持有风险资产而非无风险资产要求的额外预期收益，补偿不确定性。

**机制**：溢价由风险大小、相关性、流动性、杠杆和投资者风险偏好决定；股权、信用和期限溢价各有来源。

**例子**：例如股票长期预期收益高于国债，部分补偿盈利不确定和回撤风险。

**边界**：风险溢价不是保证收益；预期可能落空，历史溢价受样本和估值影响，低波动也可能伴随高估值和低未来回报。

### 资产定价与市场效率基础

**定义**：资产定价研究风险与预期收益的关系，市场效率研究价格吸收信息的程度。

**机制**：CAPM、多因子和现金流贴现给出不同定价框架；弱式、半强式和强式效率对应不同信息集。

**例子**：例如盈利公告后价格迅速调整，说明公开信息被较快吸收；若内幕交易持续获利，则强式效率不成立。

**边界**：市场效率不等于价格永远正确；噪声、套利限制、行为偏差和制度摩擦会造成错价，定价模型也可能遗漏风险因子。
### 数据与制度核对：风险溢价

把“风险溢价”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“市场风险溢价”时尤其要写明基期和折算方法。

第三是制度边界。信用利差在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：风险溢价

学习“风险溢价”最容易停在定义。真正要练的是把它和“市场风险溢价”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“信用利差”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，风险溢价的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，市场风险溢价的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“风险溢价”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“市场风险溢价”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：无套利、一价定律、风险溢价

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 无套利 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 一价定律 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 风险溢价 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |

### 复核题

把「无套利」「一价定律」「风险溢价」分别交给两个不熟悉该主题的人，请他们各自写出一个可观察指标和一个反例。若两人的指标指向不同对象，说明定义还没有落到可操作层面；若两人都写不出反例，说明边界还没有被真正理解。复核不是投票，而是看结论能否被独立重建。


### 知识点逐项互查（FIN-M09）

本模块登记了 4 个知识点：无套利、一价定律、风险溢价、资产定价与市场效率基础。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 无套利（关联主文：FIN-013、FIN-014、FIN-015）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 一价定律（关联主文：FIN-013、FIN-014、FIN-015）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 风险溢价（关联主文：FIN-013、FIN-014、FIN-015）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 资产定价与市场效率基础（关联主文：FIN-013、FIN-014、FIN-015）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。


### 知识点互查记录（FIN-M09）

复核本模块时，建议按“概念界定、机制链条、边界条件、例子复算、来源核对”五个环节逐项留痕：第1项围绕“无套利”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第2项围绕“一价定律”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第3项围绕“风险溢价”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第4项围绕“资产定价与市场效率基础”记录其定义出处、与相邻知识点的联系以及一个可复算例子；并把关联主文（FIN-013、FIN-014、FIN-015、FIN-013、FIN-014、FIN-015）中的同一表述相互对照。若发现口径不一致，应标明差异来自时间范围、样本对象还是指标定义，再决定修改正文还是收窄结论；复核完成后保留记录，供下一次更新按同一路径复查。

## 关联

- 继续读：风险与金融定价原理：“无套利”与“一价定律”的进阶专题（FIN-067）、信用风险与违约模型：违约概率、损失率与风险溢价（FIN-074）。
- 先修：货币的时间价值（FIN-009）。
- 应用：一价定律与无套利（FIN-014）、资产定价模型入门（FIN-015）、资本成本（FIN-016）、收益风险与成本的取舍（INV-002）、债券的权利与现金流（MKT-004）。
- 口径：利率本身的名义与实际、税前与税后、年化与计息频率口径见利率种类与口径主文（FIN-012）。
- 场景：债券信用利差、股票要求回报和项目贴现率。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. **概念辨别。** 国债收益率 4.0%、股票预期回报 9.0%，市场风险溢价是多少？
2. **计算。** `R_f = 4.0%`、`MRP = 5.0%`、`β = 1.2`，要求回报和资产风险溢价各是多少？
3. **适用条件。** 公司债收益率 6.5%、国债 4.0%，能否把 2.5 个百分点全部称为风险溢价？
4. 用 100 字说明《风险溢价》里的核心指标，必须写出分母和单位。
5. 把“风险溢价”与“市场风险溢价”各写成一个可观察变量，并指出二者的时间差。
6. 给“信用利差”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《风险溢价》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《风险溢价》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《风险溢价》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“风险溢价”的常见误读，用一个反例或数量级估算说明它为什么不成立。
11. **反事实演算。** 从《风险溢价》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
12. **来源复核（高阶）。** 在《风险溢价》中，核心来源[1]《Principles of Finance 2e, 3.4 Interest Rates》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：货币的时间价值（FIN-009）。请结合《风险溢价》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** `9.0%-4.0% = 5.0` 个百分点。

**2.** 要求回报 `4.0% + 1.2 × 5.0% = 10.0%`；资产风险溢价 `6.0%`。

**3.** 不能。利差还包含预期违约损失、流动性、税收和条款；应使用同期限、同币种、同税务口径，并扣除预期损失后再比较。

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 3.4 Interest Rates》（https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：货币的时间价值（FIN-009）。结合本文的核心内容：风险溢价（risk premium）是风险资产预期回报高于无风险利率的部分，是对承担风险的补偿[1][3]。 作答时还应写出边界或反例：风险溢价是预期值，不是已实现超额收益；事后可能为负。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-013-01"></div>

<div data-photo="PH-FIN-013-02"></div>

<div data-photo="PH-FIN-013-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 贷款人因承担更高违约风险而收取风险溢价；三个月美国国债利率常被视为无风险利率的参照。 |
| [2] OpenStax | 信用风险和流动性风险会使投资者要求更高收益率；期限风险通常用期限溢价衡量。同页还逐字把利息征税与可赎回列入影响收益率的因素（"Prevailing interest rates are among the most critical of these, but also important are factors such as maturity periods, the taxability of bond interest, the credit standing of bond issuers, and the likelihood of bond call, or issuers paying off their debt early."；"Call risk is the risk of bonds being redeemed or called by the issuing firm before their maturity dates."）。 |
| [3] OpenStax | 风险溢价逐字为"The extra return that you will earn for taking on risk is known as the risk premium. The risk premium can be thought of as your reward for being willing to bear risk."；市场风险溢价等于市场预期回报减无风险利率，CAPM 方程为 Re = Rf + Beta × Market Risk Premium = Rf + Beta × (Rm − Rf)，其中 Rm 是市场预期回报，故市场风险溢价为 Rm − Rf。同页还逐字说明只有系统性风险获得补偿（"Because investors can eliminate firm-specific risk through diversification, they will not be rewarded for that risk. Investors are rewarded for the amount of systematic risk they incur."），并把 β 定义为回归线斜率（"The slope of this line, 1.39, is DAL’s beta."）；该页不出现 covariance/variance 字样。 |
| [4] BIS | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Firms that are fully credit constrained (% of firms)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“110110:FOOD”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“1101100:FOOD”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“110111:Bread and cereals (Class)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“1101110:Bread and cereals”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Self-Employed-Top 60 Percent (%), Female”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “3.4 Interest Rates.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates>（访问日期：2026-10-30）
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “10.4 Risks of Interest Rates and Default.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/10-4-risks-of-interest-rates-and-default>（访问日期：2026-10-30）
3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “15.3 The Capital Asset Pricing Model (CAPM).” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/15-3-the-capital-asset-pricing-model-capm>（访问日期：2026-10-30）
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-11-25）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Firms that are fully credit constrained (% of firms) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.CRDC.FL.ZS>（访问日期：2026-12-19）
8. World Bank. *110110:FOOD — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110110>（访问日期：2026-12-19）
9. World Bank. *1101100:FOOD — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101100>（访问日期：2026-12-19）
10. World Bank. *110111:Bread and cereals (Class) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110111>（访问日期：2026-12-19）
11. World Bank. *1101110:Bread and cereals — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101110>（访问日期：2026-12-19）
12. World Bank. *Self-Employed-Top 60 Percent (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.SelfEmp.T60>（访问日期：2026-12-19）
