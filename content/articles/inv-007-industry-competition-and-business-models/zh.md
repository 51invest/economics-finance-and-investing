---
lang: zh-CN
title: 行业竞争与商业模式
slug: industry-competition-and-business-models
summary: 用行业结构、单位经济与资本回报判断利润能否持续：先看利润池和进入壁垒，再算客户终身价值与获客回收期；示例数字均为假设。
---


## 问题与输出

本分析回答：行业是否允许持续赚取超额回报，商业模式能否把收入转为现金和资本回报。输入是 10-K 业务与风险披露、财务数据、行业份额与单位经济；输出是行业结构、商业模式、单位经济与竞争优势判断、压力测试与反证条件。它不直接给出估值或建议。

## 输入与数据要求

- 10-K 的 Item 1“Business”要求描述公司业务，含主要产品与服务、拥有的子公司与经营市场；竞争、监管、劳工、特殊运营成本与季节性等因素属于“may also include”，即指南说“可能还包含”而非逐项强制。Item 1A“Risk Factors”写最重大的风险，且指南称公司“通常按重要性排列”（generally）[1]。
- 年报与附注：收入拆分、毛利率、资本开支、营运资本、分部数据。
- 行业数据：竞争者、份额、壁垒、价格与产能；注明口径与年份。
- 单位经济：客户数、ARPU、毛利率、流失率、CAC、回收期；同行 3–5 家、5 年。

## 假设

教学假设：订阅软件公司有 1,000 个客户，ARPU 每年 10,000 美元，毛利率 80%，年流失率 10%，CAC 为 30,000 美元。年化：每客户年毛利 8,000 美元，CAC 回收期 3.75 年，LTV 80,000 美元，LTV/CAC 2.67。

## 步骤

1. 定义市场与分析单位，避免切窄以抬高份额。
2. 画行业结构：竞争者、份额、产能、价格战、议价力、替代品与壁垒；教材对垄断竞争的界定是“许多企业相互竞争，但产品在某种程度上有差异”，且赚到利润就“必须预期有生产相似但有差异产品的企业进入”[3]；“寡头存在较高进入壁垒”是本篇按通行市场结构四分法（完全竞争、垄断、垄断竞争、寡头）所作的归类，来源 3 的那一节并无 oligopoly 相关原文（实测词面 0 次），故不挂引用。
3. 写商业模式：谁付费、买什么、如何定价、收入是否重复、成本与资本密度。
4. 算单位经济：`LTV = ARPU × 毛利率 / 流失率`（未折现，`1 / 流失率` 视作平均客户年限）；`CAC 回收期 = CAC / (ARPU × 毛利率)`，以年计，未计流失与折现；`LTV/CAC = LTV / CAC`；`ROIC = NOPAT / 投入资本`。
5. 验证优势：跨周期比较毛利率、ROIC 与现金转换；优势须来自成本、差异化、转换成本、网络效应、无形资产或规模。
6. 压力测试：价格 -10%、流失 15%、CAC +20%、成本 +10%，看哪项先打穿。本例未给成本基数，成本 +10% 只作检查项，不演示数值；实际回收期还会因流失而拉长。
7. 反证条件：份额连续两年下降、毛利率降 5 个百分点或回收期超 4 年，就重做判断。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-007-chain-title fig-inv-007-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-007-chain-title">行业竞争与商业模式：三段判断链</title>
    <desc id="fig-inv-007-chain-desc">画行业：利润池、份额与壁垒；验优势：ROIC、毛利与现金转换；压力测试：降价、流失、成本上升</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">画行业</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">利润池、份额与壁垒</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">验优势</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">ROIC、毛利与现金转换</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">压力测试</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">降价、流失、成本上升</text>
  </svg>
  <figcaption>图 1：行业竞争与商业模式的三段判断链——画行业 → 验优势 → 压力测试。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 示例

示例：价格降 10% 后 ARPU 为 9,000 美元，年毛利 7,200 美元；流失升至 15% 后，LTV 为 48,000 美元，LTV/CAC 降至 1.60，回收期升至 4.17 年。收入降 10%、流失升 5 个百分点，单位经济就恶化。单看 CAC +20%：CAC 从 30,000 美元升至 36,000 美元，回收期 `36,000 / 8,000 = 4.50` 年、LTV/CAC `80,000 / 36,000 = 2.22`，回收期已越过 4 年的反证线；若价格降 10% 与 CAC +20% 同时发生，LTV/CAC 进一步降到 `48,000 / 36,000 = 1.33`，回收期 `36,000 / 7,200 = 5.00` 年。可口可乐 2025 年 10-K 称，其浓缩液业务向授权装瓶商销售浓缩液，百事是主要竞争对手 [2]。本文判断，竞争最终要落到价格、流失和获客成本，而非份额。 原文（10-K）为： “Our concentrate operations typically generate net operating revenues by selling beverage concentrates, sometimes referred to as “beverage bases,” syrups, including fountain syrups, and certain finished beverages to authorized bottling operations (to which we typically refer as our “bottlers” or our “bottling partners”)”；竞争者表述为 “In many of the countries in which we do business, PepsiCo, Inc. is a primary competitor. Other significant competitors include, but are not limited to, Nestlé S.A., Keurig Dr Pepper Inc., Danone S.A., Suntory Beverage & Food Limited, Anheuser-Busch InBev, Kirin Holdings, Heineken N.V., Diageo plc and Red Bull GmbH” [2].

## 结果解读

行业结构决定利润池大小和稳定性，商业模式决定公司能分到多少、需要多少资本。高份额未必带来高回报：价格竞争、资本密集或议价力强时，份额只是低回报的规模。细分领导者若转换成本高、资本需求低，可能获得更高 ROIC。`ROIC = 税后经营利润率 × 资本周转率`，轻资产与重资产不能只比毛利率。最终证据是跨周期 ROIC 高于资本成本，现金流跟上利润。

## 失败条件

- 市场定义过窄或过宽，份额与竞争不可比；
- 只用管理层形容词，没有份额、价格与 ROIC 数据；
- 比较不同会计口径的毛利率，忽略资本化或租赁差异；
- 忽略资本开支与营运资本，把增长当价值；
- 用一年数据判断周期高点，忽略私募与进口竞争者；
- LTV/CAC 未定义流失口径、时间单位混用，或无反证条件。

## 验证

1. 用客户数 × ARPU 复核收入，用毛利与 CAC 复核回收期。
2. 选 3–5 家同行，统一会计口径后比较 5 年 ROIC 与现金转换。
3. 把价格、流失、CAC 各改一次，检查结论是否翻转。
4. 用两个来源核对份额，检查周期与监管是否改变壁垒。

## 复现

行业表列市场定义、竞争者、份额、壁垒、价格、议价力与替代品；商业模式表列收入、定价、成本、资本密度与分销；单位经济表列客户数、ARPU、毛利率、流失率、CAC、LTV 与回收期；附同行比较和压力测试。

<!-- kp-supplement:start -->
## 知识点精读

### 产业结构

**定义**：产业结构是行业内企业数量、集中度、进入壁垒、上下游议价和替代关系。

**机制**：五力、生命周期和监管决定利润池；高集中不一定高利润，竞争方式和产能纪律更重要。

**例子**：例如航空业进入壁垒高但资本密集、价格竞争激烈，利润长期波动。

**边界**：结构不是静态；技术、监管和全球化会改变边界，把行业集中度直接等同盈利能力会忽略竞争行为。

### 商业模式

**定义**：商业模式说明企业如何创造价值、向谁收费、成本结构和现金流循环。

**机制**：收入模式、客户获取、留存、定价权和资本强度决定可扩展性与现金转换；订阅、平台和项目制差异大。

**例子**：例如软件订阅先投入获客、后持续收费，现金流和留存决定价值；工程项目则按进度确认收入。

**边界**：商业模式不是故事；单位经济、客户终身价值、营运资本和竞争模仿决定能否持续，增长也可能烧掉现金。

### 竞争优势

**定义**：竞争优势是企业以更低成本、更高价值或更强锁定长期胜过对手的能力。

**机制**：成本优势来自规模、技术和供应链，差异化来自品牌、网络和切换成本；优势需可防御且能转化为现金流。

**例子**：例如品牌化妆品可收取溢价，但若广告成本过高，优势未必转化为利润。

**边界**：优势不是永久；技术替代、监管、客户习惯和模仿会侵蚀，护城河也可能只是行业景气或会计表象。

### 治理

**定义**：公司治理是股东、董事会、管理层和其他利益相关者的权责、监督与激励安排。

**机制**：治理通过董事会独立性、审计、披露、薪酬和投票权保护资本；控制股东、双重股权和关联交易是重点。

**例子**：例如董事会独立审计委员会约束关联交易，减少少数股东被侵占。

**边界**：治理不是只看出席和章程；家族控制、政治关系和隐性激励会影响实际决策，形式独立也可能被俘获。

### 资本配置和核心经营指标

**定义**：资本配置是管理层把现金投入 capex、并购、研发、分红、回购或还债的选择；KPI 是衡量经营效率的指标。

**机制**：ROIC、增量回报、现金流、单位成本和客户留存决定配置质量；KPI 应与战略和资本成本一致。

**例子**：例如企业用自由现金流回购低估股票，若回报高于项目投资，可能提升每股价值。

**边界**：KPI 不是越多越好；会计指标可被操纵，单一增长率会忽略资本成本，资本配置也受激励和帝国建设影响。
### 数据与制度核对：行业结构

把“行业结构”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“商业模式”时尤其要写明基期和折算方法。

第三是制度边界。竞争壁垒在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：行业结构

学习“行业结构”最容易停在定义。真正要练的是把它和“商业模式”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“竞争壁垒”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，行业结构的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，商业模式的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“行业结构”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“商业模式”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：产业结构、商业模式、竞争优势

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 产业结构 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 商业模式 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 竞争优势 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（INV-M04）

本模块登记了 5 个知识点：产业结构、商业模式、竞争优势、治理、资本配置和核心经营指标。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 产业结构（关联主文：INV-007、INV-029、INV-039）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 商业模式（关联主文：INV-007、INV-029、INV-039）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 竞争优势（关联主文：INV-007、INV-029、INV-039）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 治理（关联主文：INV-007、INV-029、INV-039）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 资本配置和核心经营指标（关联主文：INV-007、INV-029、INV-039）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。


### 知识点互查记录（INV-M04）

复核本模块时，建议按“概念界定、机制链条、边界条件、例子复算、来源核对”五个环节逐项留痕：第1项围绕“产业结构”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第2项围绕“商业模式”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第3项围绕“竞争优势”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第4项围绕“治理”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第5项围绕“资本配置和核心经营指标”记录其定义出处、与相邻知识点的联系以及一个可复算例子；并把关联主文（INV-007、INV-029、INV-039、INV-007、INV-029、INV-039）中的同一表述相互对照。若发现口径不一致，应标明差异来自时间范围、样本对象还是指标定义，再决定修改正文还是收窄结论；复核完成后保留记录，供下一次更新按同一路径复查。

## 关联

- 继续读：行业地图：从价值链到资本回报的尽调清单（INV-039）、行业与公司研究：“产业结构”与“商业模式”的案例研判（INV-057）、行业结构与护城河：五力、进入壁垒与资本回报可持续性（INV-065）。
- 必需先修：建立投资研究流程（INV-005）。
- 相关与推荐阅读：资产负债权益等式（FIN-017）、选择投资基准（INV-004）、数据单位与统计口径（RES-001）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">行业竞争与商业模式：机制链</title>
    <desc id="fig-batch-chain-desc">行业竞争与商业模式 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">行业竞争与商业模式：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">用行业结构、单位经济</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">与资本回报判断利润能…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用行业结构、单位经</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">济与资本回报判断利</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">润能否持续：先看利</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">润池和进入壁垒，再</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">算客户终身价值与获…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：本分析回</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">答：行业能否允许持续…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：本分析</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">回答：行业能否允许</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">持续赚取超额回报，</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">商业模式能否把收入</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">转为现金和资本回报…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">K 的 Item 1“Busine</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ss”要求描述公司业务…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">K 的 Item 1“Busi</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ness”要求描述公司</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">业务，含主要产品与</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">服务、拥有的子公司</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与经营市场；竞争、…</text>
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
  <figcaption>图 2：行业竞争与商业模式的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">行业竞争与商业模式：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">行业竞争与商业模式：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">市场定义过窄或过宽，份额与竞争不</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可比； 只用管理层形容词，没有份额</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、价格与 ROIC 数据；</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">比较不同会计口径的毛利率，忽略资…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：建立投资研究流程（INV-0</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">05）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：行业竞争与商业模式的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">行业竞争与商业模式：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">行业竞争与商业模式：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用行业结构、单位经济与资</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">本回报判断利润能否持续…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">市场定义过窄或过宽，份额</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与竞争不可比…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：建立投资研究流程（INV-005）</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。</text>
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
  <figcaption>图 4：行业竞争与商业模式的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念。** 为什么高市场份额不一定带来高 ROIC？
2. **计算。** 按示例数字，LTV/CAC 和回收期是多少？价格降 10%、流失升至 15% 后呢？
3. **适用条件。** 低毛利零售商与订阅软件各看哪些指标？
4. 用 100 字说明《行业竞争与商业模式》里的核心指标，必须写出分母和单位。
5. 把“行业结构”与“商业模式”各写成一个可观察变量，并指出二者的时间差。
6. 给“竞争壁垒”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《行业竞争与商业模式》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《行业竞争与商业模式》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《行业竞争与商业模式》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **反事实演算。** 从《行业竞争与商业模式》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
11. **图表解读。** 观察图 1“行业竞争与商业模式：三段判断链”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
12. **来源复核（高阶）。** 在《行业竞争与商业模式》中，核心来源[1]《How to Read a 10-K》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：建立投资研究流程（INV-005）。请结合《行业竞争与商业模式》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 利润池、资本密度、价格竞争和议价力可能让规模无法转化为回报；份额不是护城河。

**2.** 原：LTV 80,000 美元，LTV/CAC 2.67，回收期 3.75 年；变化后 LTV 48,000 美元，LTV/CAC 1.60，回收期 4.17 年。

**3.** 零售商看库存周转、毛利与营运资本；软件看流失率、CAC 回收期、LTV/CAC 与留存。

**12.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《How to Read a 10-K》（https://www.sec.gov/answers/reada10k.htm，访问日期 2026-11-03），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：建立投资研究流程（INV-005）。结合本文的核心内容：例子：例如航空业进入壁垒高但资本密集、价格竞争激烈，利润长期波动。 作答时还应写出边界或反例：例子：例如航空业进入壁垒高但资本密集、价格竞争激烈，利润长期波动。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-007-01"></div>

<div data-photo="PH-INV-007-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 10-K 的 Item 1 要求描述主要产品与服务、经营市场、竞争、监管和成本结构；Item 1A 按重要性列出风险。 10-K 指南逐字（本轮实测 200，抽取 13,114 字符）：Item 1 段为 “Item 1 - “Business” requires a description of the company’s business, including its main products and services, what subsidiaries it owns, and what markets it operates in. This section may also include information about recent events, competition the company faces, regulations that apply to it, labor issues, special operating costs, or seasonal factors.”；Item 1A 段为 “Item 1A - “Risk Factors” includes information about the most significant risks that apply to the company or to its securities. Companies generally list the risk factors in order of their importance.”。两点须写明：指南说 Item 1 “可能还包含”竞争、监管、劳工、特殊运营成本与季节性（may also include），不是逐项强制；Item 1A 的重要性排序是 “generally”（通常如此），不是硬性规则。 |
| [2] The Coca-Cola Company (filed with the U.S. Securities and Exchange Commission) | 可口可乐在 2025 年 10-K 的 Item 1 中说明，其浓缩液业务通过向授权装瓶商销售饮料浓缩液取得收入，并把百事公司列为主要竞争对手。 可口可乐 2025 财年 10-K 逐字（本轮实测 200，抽取 661,253 字符）：浓缩液业务 “Our concentrate operations typically generate net operating revenues by selling beverage concentrates, sometimes referred to as “beverage bases,” syrups, including fountain syrups, and certain finished beverages to authorized bottling operations (to which we typically refer as our “bottlers” or our “bottling partners”)”；竞争者表述 “In many of the countries in which we do business, PepsiCo, Inc. is a primary competitor. Other significant competitors include, but are not limited to, Nestlé S.A., Keurig Dr Pepper Inc., Danone S.A., Suntory Beverage & Food Limited, Anheuser-Busch InBev, Kirin Holdings, Heineken N.V., Diageo plc and Red Bull GmbH.”。据此须收窄两处：百事是“在许多经营国家里”的首要竞争者，而非全行业唯一对手（同句另列 Nestlé、Keurig Dr Pepper、Danone、Suntory、Anheuser-Busch InBev、Kirin、Heineken、Diageo 与 Red Bull）；教材式“寡头壁垒高”在本页 10.1 节无对应原文（oligopoly 词面 0 次），正文因此把该说法改为本篇按通行市场结构分类的自述，不再挂在来源 3 下。 |
| [3] OpenStax | 垄断竞争由许多出售有差异产品的企业构成，进入较容易；寡头则存在较高进入壁垒，这一区分用于判断行业竞争结构。 来源 3（OpenStax 10.1）本轮实测 200（抽取 29,926 字符）。它逐字支持 “垄断竞争由许多出售有差异产品的企业构成”以及“赚到利润就会预期同类但有差异产品的企业进入”；但它不含寡头与进入壁垒的内容（oligopoly 词面 0 次），故原 supports 里“寡头则存在较高进入壁垒”一句从本来源撤回，正文同步改为本文归类。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] FINRA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Energy use (kg of oil equivalent) per $1,000 GDP (constant 2021 PPP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“B-READY: Business Insolvency: Overall Score”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“B-READY: Business Insolvency Pillar 1: Quality of Regulations for Judicial Insolvency Proceedings”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“B-READY: Business Location: Overall Score”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“B-READY: Business Location Pillar 1: Quality of Regulations for Business Location”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission. “How to Read a 10-K.” <https://www.sec.gov/answers/reada10k.htm>（访问日期：2026-10-30）
2. The Coca-Cola Company. “Annual Report on Form 10-K for the fiscal year ended December 31, 2025.” <https://www.sec.gov/Archives/edgar/data/21344/000162828026010047/ko-20251231.htm>（访问日期：2026-10-30）
3. OpenStax. “Principles of Economics 3e, 10.1 Monopolistic Competition.” <https://openstax.org/books/principles-economics-3e/pages/10-1-monopolistic-competition>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. World Bank. *Energy use (kg of oil equivalent) per $1,000 GDP (constant 2021 PPP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EG.USE.COMM.GD.PP.KD>（访问日期：2026-12-19）
8. World Bank. *B-READY: Business Insolvency: Overall Score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BI.OS>（访问日期：2026-12-19）
9. World Bank. *B-READY: Business Insolvency Pillar 1: Quality of Regulations for Judicial Insolvency Proceedings — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BI.P1>（访问日期：2026-12-19）
10. World Bank. *B-READY: Business Location: Overall Score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BL.OS>（访问日期：2026-12-19）
11. World Bank. *B-READY: Business Location Pillar 1: Quality of Regulations for Business Location — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BL.P1>（访问日期：2026-12-19）
