---
lang: zh-CN
title: "金融机构"
slug: financial-institutions
summary: "金融机构的差别不在招牌，而在资产负债表、期限转换方式、收入来源与监管边界。"
---


## 定义

**金融机构**（financial institutions）指吸收存款、发放贷款、管理资产、承保风险、运营支付清算或提供其他金融服务的组织。它们可分为存款机构与非存款机构，差别不在名称，而在资产负债表、期限转换方式、收入来源与监管边界[2][3]。理解一家机构，要先看它持有什么资产、欠谁什么负债、靠什么收费。

## 直觉

银行用存款发放贷款，赚取利差；资产管理公司替客户管理资金，赚取管理费；保险公司先收保费、后赔付，持有准备金；清算机构不直接持有存款，却通过保证金与违约基金承担交易对手风险。四种机构的收入与风险结构完全不同。

## 正式表达

### 银行

**银行**（banks）以存款、同业负债与资本为资金来源，持有贷款、证券与准备金。贷款发放同时扩张银行资产负债表并创造存款货币，偿还贷款时这部分货币消失[1]。核心功能是期限转换与信用创造；核心风险是挤兑、信用损失与流动性错配。

### 证券机构

**证券公司**（securities firms）从事承销、经纪、自营与做市。收入来自佣金、承销费、价差与投资收益；风险来自库存、杠杆、客户违约与市场波动。

### 资产管理

**资产管理**（asset management）以受托责任管理客户组合，收入多为管理费与业绩费。它通常不把客户资产放在自己资产负债表内，但会承担忠诚、审慎、适当性与利益冲突责任[4]。

### 保险与养老金

**保险**（insurance）通过承保、准备金与再保险管理风险；**养老金**（pensions）通过长期缴费与投资积累负债[3]。两者的共同点是长期负债与精算假设，差别在于风险池与给付承诺。

### 交易与清算

**交易与清算机构**（trading and clearing institutions）运营交易所、中央对手方（CCP）与结算系统。CCP 通过多边净额、保证金与违约瀑布管理交易对手风险；保证金应覆盖违约后平仓间隔的潜在敞口，并定期压力测试[5]。

### 影子银行

**影子银行**（shadow banking）指在传统银行监管边界外承担信用中介、期限转换或杠杆功能的机构与活动[6]。它不是“非法”的同义词；风险来自不透明、挤兑易感与监管套利，而不是名称本身。

## 适用条件

1. 机构分类要看法律实体与功能，不能只看牌照名称；同一集团可能同时经营多类业务。
2. 资产负债表分析要区分表内与表外、客户资产与自有资产；混在一起会高估或低估风险。
3. 清算机构的风险管理依赖保证金模型、抵押品流动性与违约基金；压力测试假设改变，结论会变。
4. 影子银行的边界随监管变化；把一切非银活动都叫影子银行会失去分析精度。

## 例子与计算

假设银行 A 与资产管理公司 B 的简化结构如下，数字为本文教学假设。

| 项目 | 银行 A | 资产管理公司 B |
| --- | --- | --- |
| 自有资产 | 贷款 90、准备金 10 | 自有现金 5 |
| 客户资产 | 无 | 管理组合 200 |
| 主要负债 | 存款 100 | 无客户存款；受托责任 |
| 主要收入 | 净息差 | 管理费 |
| 主要风险 | 挤兑、信用损失 | 受托责任、利益冲突 |

银行 A 用 100 元存款支撑 90 元贷款，风险在表内；资产管理公司 B 管理 200 元客户资产，风险更多在受托与治理层面。把两者都叫“金融机构”没有错，但用同一套资本充足率去要求它们，会错配风险工具。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-fin-026-chain-title fig-fin-026-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-fin-026-chain-title">金融机构：三段判断链</title>
    <desc id="fig-fin-026-chain-desc">机构资产负债表：银行、证券、资管、保险各承担不同风险；期限与信用转换：短负债配长资产，信用风险留在表内；监管按功能匹配：工具跟着风险走，而不是只按牌照</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">机构资产负债表</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">银行、证券、资管、保险各承担不同风险</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">期限与信用转换</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">短负债配长资产，信用风险留在表内</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">监管按功能匹配</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">工具跟着风险走，而不是只按牌照</text>
  </svg>
  <figcaption>图 1：金融机构的三段判断链——机构资产负债表 → 期限与信用转换 → 监管按功能匹配。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 常见误解

**所有金融机构都是银行。** 银行、券商、资管、保险、养老金与清算机构的资产负债表和风险结构不同，监管工具也不同。

**影子银行就是非法金融。** 影子银行描述的是监管边界外的信用中介功能；合法性取决于具体业务与辖区规则。

<!-- kp-supplement:start -->
## 知识点精读

### 银行

**定义**：银行是吸收存款、发放贷款、提供支付并承担期限转换的受监管金融中介。

**机制**：银行通过存贷利差、费用和资本市场业务获利；资本、流动性和存款保险约束风险。

**例子**：例如商业银行吸收家庭存款、发放按揭并向企业提供流动资金贷款。

**边界**：银行不是单一业务；批发银行、零售银行和投资银行风险不同，影子银行和数字银行也改变边界。

### 证券机构

**定义**：证券机构从事经纪、承销、自营、研究和资产管理，连接发行人与投资者并承担市场风险。

**机制**：经纪收取佣金、承销赚取价差、自营用自有资本交易；净资本、客户资产隔离和适当性管理约束行为。

**例子**：例如投行为企业发行股票承销并组织路演，经纪部门为投资者执行交易。

**边界**：证券机构不是单纯通道；自营、做市和资管可能产生利益冲突，杠杆和流动性错配会放大风险。

### 资管

**定义**：资产管理是受托管理客户资金、按策略投资并收取管理费和业绩报酬的业务。

**机制**：资管通过组合、研究和交易实现收益，受托责任、估值、披露和流动性匹配决定投资者保护。

**例子**：例如公募基金汇集散户资金投资股票债券，按净值申赎并每日披露。

**边界**：资管不是银行存款；净值波动、赎回压力和策略容量会让投资者亏损，管理人激励也可能与客户期限不匹配。

### 保险

**定义**：保险通过集合保费对特定风险提供赔付，把个人不确定损失转化为可预测的成本。

**机制**：保险公司承保、定价、投资和准备金管理；大数法则、逆选择、道德风险和资本约束决定可持续性。

**例子**：例如健康险集合大量投保人保费，为少数大病患者支付医疗费用。

**边界**：保险不是存款或保证收益；除外责任、等待期、免赔额和偿付能力会影响理赔，承保周期也会带来亏损。

### 养老金

**定义**：养老金是为退休收入积累或支付待遇的制度，分为现收现付、基金积累和混合模式。

**机制**：缴费、投资收益、寿命和人口结构决定可持续性；DB 承诺待遇，DC 把投资风险给个人。

**例子**：例如企业 DC 计划按工资缴费并投资基金，退休时账户余额决定收入。

**边界**：养老金不是单纯储蓄；资格、便携性、费用、长寿风险和代际公平都重要，基金破产会波及成员。

### 交易与清算机构

**定义**：交易与清算机构提供撮合、登记、清算和结算基础设施，是金融市场的公用平台。

**机制**：交易所、中央对手方和托管机构通过规则、保证金和违约基金管理系统风险；准入和治理影响竞争。

**例子**：例如股票交易所撮合买卖，中央对手方介入成为所有交易对手，降低双边信用风险。

**边界**：基础设施不是中性平台；垄断、技术故障、治理冲突和相互关联会形成单点故障，跨境协调也不完整。

### 影子银行

**定义**：影子银行是受较少监管、从事信用中介和期限转换的机构或活动，如货币基金、信托贷款、证券化和回购。

**机制**：影子银行填补银行信贷缺口、提高杠杆和期限错配，但缺乏存款保险和央行常规支持。

**例子**：例如货币基金投资短期票据并向投资者提供类似存款的流动性，但净值会波动。

**边界**：影子银行不是非法金融；它是监管边界的结果，挤兑、滚动融资和隐性担保会引发系统风险，监测口径也困难。
### 数据与制度核对：银行

把“银行”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“证券公司”时尤其要写明基期和折算方法。

第三是制度边界。资产管理在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：银行

学习“银行”最容易停在定义。真正要练的是把它和“证券公司”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“资产管理”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，银行的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，证券公司的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“银行”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“证券公司”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

### 复核题：银行

1. 用一句话说明“银行”的分子、分母和单位，再说明它与“证券公司”不是同一个指标。
2. 给出一个“资产管理”改变后结论翻转的例子，标明改变了哪条规则。
3. 找一组跨期数据，说明季调、基期或修订如何改变方向。
4. 设计一个换主体后的检验：从企业换到家庭，或从银行换到基金，哪些参数必须重估？
5. 写一条可证伪判断：如果哪一个可观察信号出现，就应放弃本文结论？

五题不要求长答，但每题必须留下数字、日期或来源位置。答不出来，说明模块还停留在名词层；能答出来，才具备把概念迁移到新数据上的最低条件。

<!-- kp-supplement:end -->


### 知识点逐项互查（FIN-M06）

本模块登记了 7 个知识点：银行、证券机构、资管、保险、养老金、交易与清算机构、影子银行。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 银行（关联主文：FIN-026、FIN-032）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 证券机构（关联主文：FIN-026、FIN-032）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 资管（关联主文：FIN-026、FIN-032）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 保险（关联主文：FIN-026、FIN-032）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 养老金（关联主文：FIN-026、FIN-032）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 交易与清算机构（关联主文：FIN-026、FIN-032）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 影子银行（关联主文：FIN-026、FIN-032）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 数值边界

设银行 100 元资产中贷款 45、证券 25、现金 30；利息收入 50、费用收入 30、交易收入 20。券商交易资产占 60、利息收入只占 10；资管投资资产占 30、费用收入占 60。招牌不重要，资产负债表和收入来源才说明风险。

边界在于期限转换、杠杆和监管；同一业务在不同机构的法律主体和资本规则不同。以上为教学假设。

## 关联

- 继续读：银行 ALM：HTM 证券、未保险存款与利率冲击（FIN-054）、SVB 2023：HTM 证券、未保险存款与利率冲击（FIN-055）。
| 知识 ID | 标题 | 关系 |
| --- | --- | --- |
| FIN-003 | 银行资产负债表 | 先修 |
| FIN-004 | 存款贷款与信用创造 | 建议阅读 |
| FIN-005 | 中央银行资产负债表 | 建议阅读 |
| FIN-007 | 支付清算与结算 | 建议阅读 |
- 背景入口：[7][8] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">金融机构：机制链</title>
    <desc id="fig-batch-chain-desc">金融机构 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">金融机构：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">金融机构的差别不在招</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">牌，而在资产负债表、…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金融机构的差别不在</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">招牌，而在资产负债</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">表、期限转换方式、</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收入来源与监管范围</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：金融机构（finan</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">cial institutions…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：金融机构（fin</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ancial instituti</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ons）指吸收存款、</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">发放贷款、管理资产</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、承保风险、运营支…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设银行 A 与资产管</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">理公司 B 的简化结构…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设银行 A</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与资产管理公司 B</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的简化结构如下，数</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">字为本文教学假设。</text>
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
  <figcaption>图 2：金融机构的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">金融机构：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">金融机构：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">机构分类要看法律实体与功能，不能</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">只看牌照名称；同一集团可能同时经</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">营多类业务。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">所有金融机构都是银行。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：金融机构的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">金融机构：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">金融机构：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金融机构的差别不在招牌，</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">而在资产负债表、期限转换…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">机构分类要看法律实体与功</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">能，不能只看牌照名称；同…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">所有金融机构都是银行。</text>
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
  <figcaption>图 4：金融机构的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

另两张数值图把本文的关键数字放进坐标，用于检查边界；图中数字均为教学假设。

<figure>
  <svg role="img" aria-labelledby="fig-fin-026-financial-institutions-zh-5-title fig-fin-026-financial-institutions-zh-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-026-financial-institutions-zh-5-title">资产负债表结构（教学假设）</title>
    <desc id="fig-fin-026-financial-institutions-zh-5-desc">资产负债表结构。同样叫“金融”，资产结构和期限转换完全不同。图中数字为教学假设，不是真实统计。</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">资产负债表结构</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">银行、券商、资管、保险、清算</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">%</text>
    <line x1="54" y1="236" x2="430" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">60</text>
<line x1="54" y1="139.5" x2="430" y2="139.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="142.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">40.2</text>
<line x1="54" y1="187.0" x2="430" y2="187.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="190.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">20.4</text>
<line x1="54" y1="236.0" x2="430" y2="236.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="239.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    <rect x="70.5" y="128.0" width="42.1" height="108.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="91.6" y="123.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">45</text><text x="91.6" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">银行</text>
<rect x="145.7" y="92.0" width="42.1" height="144.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="166.8" y="87.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">60</text><text x="166.8" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">券商</text>
<rect x="220.9" y="164.0" width="42.1" height="72.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="242.0" y="159.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">30</text><text x="242.0" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">资管</text>
<rect x="296.1" y="104.0" width="42.1" height="132.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="317.2" y="99.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">55</text><text x="317.2" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">保险</text>
<rect x="371.3" y="188.0" width="42.1" height="48.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="392.4" y="183.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">20</text><text x="392.4" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">清算</text>
  </svg>
  <figcaption>图 5：资产负债表结构（教学假设）。同样叫“金融”，资产结构和期限转换完全不同；单位：%。样本：本文教学算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-026-financial-institutions-zh-6-title fig-fin-026-financial-institutions-zh-6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-026-financial-institutions-zh-6-title">收入来源占比（教学假设）</title>
    <desc id="fig-fin-026-financial-institutions-zh-6-desc">收入来源占比。银行靠利息，资管靠费用，券商和清算靠交易；收入结构决定风险暴露。图中数字为教学假设，不是真实统计。</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">收入来源占比</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">利息、费用、交易</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">%</text>
    <line x1="54" y1="64" x2="72" y2="64" stroke="var(--accent)" stroke-width="2.2"/><text x="77" y="67" font-size="8" fill="var(--text)" font-family="inherit">利息</text>
<line x1="204" y1="64" x2="222" y2="64" stroke="var(--muted)" stroke-width="2.2"/><text x="227" y="67" font-size="8" fill="var(--text)" font-family="inherit">费用</text>
    <line x1="54" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">60</text>
<line x1="54" y1="137.5" x2="430" y2="137.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="140.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">40.2</text>
<line x1="54" y1="183.1" x2="430" y2="183.1" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="186.1" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">20.4</text>
<line x1="54" y1="230.0" x2="430" y2="230.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="233.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    
    <path d="M54.0 115.0 L148.0 207.0 L242.0 218.5 L336.0 184.0 L430.0 218.5" fill="none" stroke="var(--accent)" stroke-width="2.2"/>
<circle cx="54.0" cy="115.0" r="3.2" fill="var(--accent)"/><text x="54.0" y="108.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">50</text>
<circle cx="148.0" cy="207.0" r="3.2" fill="var(--accent)"/><text x="148.0" y="200.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">10</text>
<circle cx="242.0" cy="218.5" r="3.2" fill="var(--accent)"/><text x="242.0" y="211.5" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">5</text>
<circle cx="336.0" cy="184.0" r="3.2" fill="var(--accent)"/><text x="336.0" y="177.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">20</text>
<circle cx="430.0" cy="218.5" r="3.2" fill="var(--accent)"/><text x="430.0" y="211.5" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">5</text>
<path d="M54.0 161.0 L148.0 138.0 L242.0 92.0 L336.0 195.5 L430.0 184.0" fill="none" stroke="var(--muted)" stroke-width="2.2"/>
<circle cx="54.0" cy="161.0" r="3.2" fill="var(--muted)"/><text x="54.0" y="154.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">30</text>
<circle cx="148.0" cy="138.0" r="3.2" fill="var(--muted)"/><text x="148.0" y="131.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">40</text>
<circle cx="242.0" cy="92.0" r="3.2" fill="var(--muted)"/><text x="242.0" y="85.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">60</text>
<circle cx="336.0" cy="195.5" r="3.2" fill="var(--muted)"/><text x="336.0" y="188.5" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">15</text>
<circle cx="430.0" cy="184.0" r="3.2" fill="var(--muted)"/><text x="430.0" y="177.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">20</text>
    <text x="54.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">银行</text>
<text x="148.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">券商</text>
<text x="242.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">资管</text>
<text x="336.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">保险</text>
<text x="430.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">清算</text>
  </svg>
  <figcaption>图 6：收入来源占比（教学假设）。银行靠利息，资管靠费用，券商和清算靠交易；收入结构决定风险暴露；单位：%。样本：本文教学算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-026-bank-branches-7-zh-t wbf-fin-026-bank-branches-7-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-026-bank-branches-7-zh-t">商业银行分支网点密度：五国（2012—2023）</title>
<desc id="wbf-fin-026-bank-branches-7-zh-d">世界银行每 10 万成年人拥有的商业银行分支网点数，2012—2023 年五国完整年度序列，共 12 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,209.3 76.5,208.9 111.1,207.6 145.6,204.9 180.2,203.3 214.7,203.3 249.3,202.9 283.8,203.0 318.4,203.4 352.9,203.4 387.5,203.3 422.0,203.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,56.7 76.5,63.6 111.1,70.4 145.6,68.8 180.2,72.1 214.7,77.1 249.3,79.1 283.8,81.6 318.4,86.1 352.9,93.5 387.5,99.7 422.0,103.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,61.1 76.5,61.4 111.1,61.5 145.6,60.2 180.2,60.7 214.7,61.5 249.3,61.5 283.8,62.2 318.4,62.3 352.9,61.9 387.5,62.1 422.0,62.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,172.7 76.5,168.8 111.1,170.7 145.6,173.5 180.2,176.4 214.7,179.7 249.3,189.9 283.8,191.0 318.4,200.1 352.9,210.0 387.5,213.3 422.0,215.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,190.2 76.5,186.5 111.1,180.8 145.6,177.0 180.2,173.2 214.7,171.8 249.3,172.2 283.8,171.5 318.4,170.7 352.9,171.6 387.5,172.3 422.0,171.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">37 个/10 万成年人</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">4.4 个/10 万成年人</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2012</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 7：商业银行分支网点密度：五国（2012—2023）。单位：个/10 万成年人；样本：2012—2023 年5国完整年度序列，共 12 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（FB.CBK.BRCH.P5），见来源[14]；可复算数据表：docs/data-verification/wb-fin-026-bank-branches.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-026-atm-density-8-zh-t wbf-fin-026-atm-density-8-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-026-atm-density-8-zh-t">ATM 密度：五国（2006—2024）</title>
<desc id="wbf-fin-026-atm-density-8-zh-d">世界银行每 10 万成年人拥有的 ATM 数，2006—2024 年五国完整年度序列，共 19 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,206.0 63.1,202.8 84.2,197.9 105.3,192.2 126.4,185.4 147.6,177.9 168.7,168.2 189.8,155.8 210.9,144.7 232.0,114.9 253.1,108.6 274.2,104.9 295.3,87.7 316.4,89.9 337.6,100.4 358.7,108.7 379.8,115.3 400.9,121.7 422.0,127.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,215.3 63.1,214.4 84.2,213.2 105.3,211.8 126.4,209.2 147.6,207.1 168.7,204.2 189.8,201.7 210.9,195.2 232.0,192.6 253.1,190.6 274.2,189.5 295.3,190.1 316.4,191.0 337.6,190.3 358.7,190.4 379.8,185.8 400.9,185.4 422.0,185.9"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,73.1 63.1,70.1 84.2,66.6 105.3,62.9 126.4,57.7 147.6,59.9 168.7,61.0 189.8,56.7 210.9,57.3 232.0,61.2 253.1,65.1 274.2,70.7 295.3,72.3 316.4,59.6 337.6,61.8 358.7,67.4 379.8,65.4 400.9,82.7 422.0,97.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,205.2 63.1,203.9 84.2,201.8 105.3,200.5 126.4,201.9 147.6,197.4 168.7,171.9 189.8,163.6 210.9,153.9 232.0,148.7 253.1,146.7 274.2,145.5 295.3,146.2 316.4,147.3 337.6,149.5 358.7,154.0 379.8,154.9 400.9,157.4 422.0,157.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,171.6 63.1,166.0 84.2,162.5 105.3,160.5 126.4,157.4 147.6,157.8 168.7,152.4 189.8,152.5 210.9,150.0 232.0,146.6 253.1,144.2 274.2,142.6 295.3,138.1 316.4,134.3 337.6,133.3 358.7,132.8 379.8,129.0 400.9,125.8 422.0,124.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">129.2 台/10 万成年人</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-6.6 台/10 万成年人</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2006</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">印度</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">巴西</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">印度尼西亚</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">墨西哥</text>
</svg>
  <figcaption>图 8：ATM 密度：五国（2006—2024）。单位：台/10 万成年人；样本：2006—2024 年5国完整年度序列，共 19 个年度观测（中国、印度、巴西、印度尼西亚、墨西哥）；数据来源：World Bank Open Data（FB.ATM.TOTL.P5），见来源[15]；可复算数据表：docs/data-verification/wb-fin-026-atm-density.csv。</figcaption>
</figure>

## 练习

1. 概念辨别：按资产负债表与收入来源区分银行、资产管理公司与清算机构。
2. 计算或推理：在上例中，若银行 A 的存款变为 120、贷款仍为 90、准备金为 30，期限错配如何变化？
3. 适用条件：说明中央对手方在什么情况下可能放大而不是降低系统风险。
4. 结合《金融机构》：**边界检查。** 列出两个会让本文结论失效的条件，并说明你会用什么数据发现它们。
5. 结合《金融机构》：**比较阅读。** 与同模块的另外一篇主文相比，本文多回答了哪个问题、少回答了哪个？
6. 结合《金融机构》：**决策场景。** 给一个你熟悉的真实场景，写出做决定前必须核对的三项数据和一项反例。
7. **概念复述。** 用不超过三句话解释“银行”，并举一个它不适用的小例子。
8. **机制链。** 把“银行”到“证券公司”的传导写成三步，指出哪一步最依赖未言明的假设。
9. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“银行”相关来源是否真的支持原句，一项查反事实是否可证伪。
10. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“银行”的常见误读，用一个反例或数量级估算说明它为什么不成立。
11. **来源复核（高阶）。** 在《金融机构》中，核心来源[1]《What is money?》（European Central Bank）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：| FIN-003 | 银行资产负债表 | 先修 |。请结合《金融机构》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 European Central Bank 的《What is money?》（https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：| FIN-003 | 银行资产负债表 | 先修 |。结合本文的核心内容：金融机构（financial institutions）指吸收存款、发放贷款、管理资产、承保风险、运营支付清算或提供其他金融服务的组织。 作答时还应写出边界或反例：机构分类要看法律实体与功能，不能只看牌照名称；同一集团可能同时经营多类业务。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-026-01"></div>

<div data-photo="PH-FIN-026-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] European Central Bank | 现代货币包括央行货币与商业银行货币；商业银行通过扩张资产负债表、发放贷款创造存款货币，借款偿还时这部分货币消失；货币具有交换媒介、计价单位和价值贮藏三项职能。 |
| [2] Board of Governors of the Federal Reserve System | 美联储 H.8 按银行信贷、证券、贷款与租赁、现金资产、存款和借款等类别报告商业银行的资产与负债。 |
| [3] OpenStax | 金融机构分为存款机构（商业银行、储蓄机构、信用合作社）与非存款机构（保险公司、养老基金、经纪公司、金融公司）；它们作为中介把储蓄者的资金投向贷款等资产；保险公司收取保费并投资于股票、债券、房地产与贷款。 |
| [4] U.S. Securities and Exchange Commission | 投资顾问对客户负有受托义务，须以客户最佳利益行事，承担忠诚与审慎义务；应避免或充分披露可能影响建议独立性的利益冲突；不得为自身或他人利益使用客户资产。 |
| [5] Bank for International Settlements | 中央对手方应通过基于风险、定期审查的保证金制度覆盖对所有产品的信用敞口；初始保证金应覆盖参与者在违约后平仓间隔内的潜在未来敞口，并至少达到单尾 99% 置信水平；还应每日盯市并收取变动保证金。 |
| [6] Financial Stability Board | 影子银行可概括为“完全或部分发生在常规银行体系之外的信用中介”；这类中介若以短期融资支持长期信贷并加杠杆，可能产生类银行风险；风险可在实体层面，也可在交易链中分段累积并反馈到银行体系。 |
| [7] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [8] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [9] World Bank | 世界银行世界发展指标（WDI）“Account ownership at a financial institution or with a mobile-money-service provider, poorest 40% (% of population ages 15+)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Firms adopting energy management measures to reduce emissions (% of firms)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Firms experiencing electrical outages (% of firms)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Firms competing against unregistered firms (% of firms)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“Firms monitoring own CO2 emissions (% of firms)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [14] 世界银行 | 用于展示五国实体网点密度的差异；网点数量只反映一种渠道，数字支付与代理网点可以部分替代它，不能单独代表金融服务可得性。 |
| [15] 世界银行 | 用于展示五国现金自助渠道的普及程度；ATM 数量反映物理基础设施，移动支付可以替代它，因此不等于整体支付便利性。 |

## 来源

1. European Central Bank. *What is money?*. European Central Bank. https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html（访问日期：2026-10-30）
2. Board of Governors of the Federal Reserve System. *Assets and Liabilities of Commercial Banks in the United States (H.8)*. Board of Governors of the Federal Reserve System. https://www.federalreserve.gov/releases/h8/current/default.htm（访问日期：2026-10-30）
3. Lawrence J. Gitman; Carl McDaniel; Amit Shah; Monique Reece; Linda K. B. Pankratz. *Introduction to Business, 15.3 U.S. Financial Institutions*. OpenStax. https://openstax.org/books/introduction-business/pages/15-3-u-s-financial-institutions（访问日期：2026-11-21）
4. U.S. Securities and Exchange Commission. *Information for Newly-Registered Investment Advisers*. U.S. Securities and Exchange Commission. https://www.sec.gov/resources-small-businesses/capital-raising-building-blocks/investment-advisers（访问日期：2026-11-21）
5. Committee on Payments and Market Infrastructures; International Organization of Securities Commissions. *Principles for Financial Market Infrastructures*. Bank for International Settlements. https://www.bis.org/committees/cpmi/pfmi/overview（访问日期：2026-11-21）
6. Financial Stability Board. *Transforming Shadow Banking into Resilient Market-based Finance*. Financial Stability Board. https://www.financialstabilityboard.org/2015/11/fsb-publishes-reports-on-transforming-shadow-banking-into-resilient-market-based-finance/（访问日期：2026-11-21）
7. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
8. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
9. World Bank. *Account ownership at a financial institution or with a mobile-money-service provider, poorest 40% (% of population ages 15+) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FX.OWN.TOTL.40.ZS>（访问日期：2026-12-19）
10. World Bank. *Firms adopting energy management measures to reduce emissions (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.ENGM.ZS>（访问日期：2026-12-19）
11. World Bank. *Firms experiencing electrical outages (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.ELC.OUTG.ZS>（访问日期：2026-12-19）
12. World Bank. *Firms competing against unregistered firms (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.CMPU.ZS>（访问日期：2026-12-19）
13. World Bank. *Firms monitoring own CO2 emissions (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.CO2.ZS>（访问日期：2026-12-19）
14. World Bank. *World Bank Open Data indicator FB.CBK.BRCH.P5: Commercial bank branches (per 100,000 adults)*. World Bank. <https://data.worldbank.org/indicator/FB.CBK.BRCH.P5>（访问日期：2026-12-21）
15. World Bank. *World Bank Open Data indicator FB.ATM.TOTL.P5: Automated teller machines (ATMs) (per 100,000 adults)*. World Bank. <https://data.worldbank.org/indicator/FB.ATM.TOTL.P5>（访问日期：2026-12-21）
