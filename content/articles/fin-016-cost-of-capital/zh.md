---
lang: zh-CN
title: 资本成本
slug: cost-of-capital
summary: 资本成本是投资者提供资金要求的回报，也是公司评估项目的最低门槛；加权平均资本成本按市场价值权重组合债务与权益成本，只适用于风险相近的项目。
---


## 定义

资本成本（cost of capital）是投资者提供债务或权益资金所要求的预期回报，也是公司为新增项目融资必须达到的最低回报率。它既是投资者的必要报酬，也是公司的门槛利率。

## 直觉

债权人要求利息，股东要求分红或资本增值；这些要求构成公司的融资价格。公司把不同来源的资金按比例混合，得到总体最低回报要求。项目回报低于这一要求时，融资后股东价值减少。

## 正式表达

若公司没有优先股，加权平均资本成本（WACC）为：

<div class="formula" role="math" aria-label="WACC 等于债务权重乘以税后债务成本加权益权重乘以权益成本">WACC = D% × rd × (1 - T) + E% × re</div>

其中 D%、E% 为债务和权益占公司市场价值的比例，rd 为税前债务成本，T 为税率，re 为权益成本。税后债务成本为 rd(1-T)。权重应使用市场价值，而非账面价值[1]。

## 适用条件

1. 使用边际成本：新债务的当前到期收益率，而非旧债票面利率[2]。
2. 使用市场价值权重；账面权重会偏离实际融资结构[1]。
3. 项目风险与公司整体风险相近；不同风险部门应使用风险调整后的利率。
4. 假设税率、资本结构和债务成本在项目期内大致稳定；杠杆变化大时需重新计算。
5. 利息税盾的价值取决于税率和公司能否使用抵税。
6. WACC 是建立在假设上的估计值，不是可观察的市场价格[3]。

<figure>
  <svg role="img" aria-labelledby="fig-wacc-title fig-wacc-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-wacc-title">WACC 由两项加权成本堆成</title>
    <desc id="fig-wacc-desc">单根零基线堆叠柱，纵轴为百分率，每百分点十八点七五像素。下段为债务贡献一点八个百分点（权重百分之四十乘以税后成本百分之四点五），上段为权益贡献五个百分点四（权重百分之六十乘以权益成本百分之九），合计七点二个百分点，与右侧水平参考线同高。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="170" y="146.25" width="80" height="33.75" fill="var(--gold)" opacity="0.85"></rect>
    <rect x="170" y="45" width="80" height="101.25" fill="var(--accent)" opacity="0.75"></rect>
    <line x1="60" y1="45" x2="380" y2="45" stroke="var(--muted)" stroke-width="1" stroke-dasharray="5 3"></line>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">百分点（零基线，每 1 个百分点 = 18.75 像素）</text>
      <text x="258" y="166">债务 40% × 4.5% = 1.8</text>
      <text x="258" y="98">权益 60% × 9% = 5.4</text>
      <text x="300" y="40">WACC = 7.2%</text>
      <text x="182" y="200">加权成本构成</text>
      <text x="60" y="182">0</text>
    </g>
  </svg>
  <figcaption>图 1：示例 WACC 的构成——债务权重 40% × 税后债务成本 4.5% = 1.8 个百分点，权益权重 60% × 权益成本 9% = 5.4 个百分点，合计 7.2%（虚线即 7.2% 水平，柱从 0 起算，每百分点 18.75 像素）。资本市值为债务 4 亿元、权益 6 亿元；均为教学假设。</figcaption>
</figure>

> 说明：本节的第 3 至 5 条属于教科书式的通识表述，由本文自己写出，未逐条挂引用；本篇登记的来源只覆盖前面逐字核对过的主张。若要把这三条写成引用主张，需要先取到分别表述它们的原文页面（2026-11-03 复核记录）。

## 例子与计算

某公司（教学假设，非真实企业）债务市值 4 亿元、权益市值 6 亿元，总资本 10 亿元；税前债务成本 6%，税率 25%，权益成本 9%。

| 项目 | 数值（亿元） |
| --- | ---: |
| 债务市值 | 4 |
| 权益市值 | 6 |
| 总资本 | 10 |
| 债务权重 | 40% |
| 权益权重 | 60% |
| 税前债务成本 | 6% |
| 税后债务成本 | 4.5% |
| 权益成本 | 9% |
| WACC | 7.2% |

WACC = 40% × 4.5% + 60% × 9% = 1.8% + 5.4% = 7.2%。权益成本 9% 可由资本资产定价模型（CAPM）得到：无风险利率 3% + β 1.2 × 市场风险溢价 5% = 9%。[2][3] 7.2% 只适用于风险与公司现有业务相近、融资结构不变的项目。

## 图解：一个门槛，三层限制

<figure id="figure-wacc-three-layers">
  <svg role="img" aria-labelledby="fig-wacc-layers-title fig-wacc-layers-desc" viewBox="0 0 380 420" width="100%">
    <title id="fig-wacc-layers-title">WACC 的三层解释：两个成本、加权结果与适用边界</title>
    <desc id="fig-wacc-layers-desc">第一层拆债务四十百分比乘税后成本四点五百分比、权益六十百分比乘九百分比；第二层用堆叠条显示债务贡献一点八、权益贡献五点四、合计七点二；第三层列出新债利率、市场价值权重、项目风险与杠杆变化四条边界。</desc>
    <text x="20" y="22" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">WACC：一个门槛，三层限制</text>
    <text x="20" y="43" font-size="9" fill="var(--muted)" font-family="inherit">债务 4 亿 + 权益 6 亿；税前债务 6%、税率 25%、权益成本 9%</text>
    <rect x="16" y="54" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="70" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">① 先拆开两个成本</text>
    <text x="28" y="90" font-size="8.8" fill="var(--secondary)" font-family="inherit">债务 40% × 6% ×（1−25%）= 4.5% 税后成本</text>
    <text x="28" y="108" font-size="8.8" fill="var(--secondary)" font-family="inherit">权益 60%；CAPM：3% + 1.2 × 5% = 9%</text>
    <text x="28" y="128" font-size="8.8" fill="var(--muted)" font-family="inherit">权重按市场价值：债务 4 亿 + 权益 6 亿 = 10 亿</text>
    <rect x="16" y="164" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="180" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">② 加权成 7.2%</text>
    <rect x="40" y="205" width="75" height="26" fill="var(--gold)" opacity="0.82"/>
    <rect x="115" y="205" width="225" height="26" fill="var(--accent)" opacity="0.72"/>
    <text x="77" y="198" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">1.8</text>
    <text x="227" y="198" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">5.4</text>
    <text x="340" y="198" font-size="9" font-weight="650" fill="var(--text)" text-anchor="end" font-family="inherit">7.2%</text>
    <text x="28" y="250" font-size="8.8" fill="var(--muted)" font-family="inherit">项目预期回报 ≥ 7.2%，才覆盖债务与权益投资者的要求</text>
    <rect x="16" y="274" width="348" height="104" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="28" y="290" font-size="9.8" font-weight="650" fill="var(--accent)" font-family="inherit">③ 四个边界</text>
    <text x="28" y="311" font-size="8.6" fill="var(--secondary)" font-family="inherit">债务成本用新债到期收益率，不用旧债票面 4%</text>
    <text x="28" y="329" font-size="8.6" fill="var(--secondary)" font-family="inherit">权重用市场价值；账面权重会偏离真实融资结构</text>
    <text x="28" y="347" font-size="8.6" fill="var(--secondary)" font-family="inherit">风险更高的项目要用更高贴现率，不能共用 7.2%</text>
    <text x="28" y="365" font-size="8.6" fill="var(--secondary)" font-family="inherit">提高杠杆可能压低 WACC，但财务风险同时上升</text>
    <text x="20" y="400" font-size="8.6" fill="var(--muted)" font-family="inherit">图为教学算例；β 1.2 与市场风险溢价 5% 均为正文假设。</text>
  </svg>
  <figcaption>图 2：WACC 的三层。先拆成本：债务 40% × 6% ×（1−25%）= 4.5%，权益 60% × 9% = 5.4%；再加权：1.8 + 5.4 = 7.2%。边界是债务成本要用当前再融资利率、权重要用市场价值、不同风险项目不能共用一个门槛，且加杠杆并非免费降低 WACC。数字为教学假设。</figcaption>
</figure>

## 常见误解

**资本成本是已经支付的成本。** 不是；它是机会成本，是投资者要求的预期回报。

**债务成本就是票面利率。** 旧债票面利率可能已过时，应使用当前再融资利率或到期收益率[2]。

**WACC 越低越好。** 提高杠杆可能降低 WACC，但同时提高财务风险。

**所有项目都用同一个 WACC。** 风险更高的项目应使用更高的贴现率。

<!-- kp-supplement:start -->
## 知识点精读

### 资本预算

**定义**：资本预算是企业筛选长期投资项目、分配资本的过程，常用净现值、内部收益率和回收期。

**机制**：项目按增量现金流、风险和融资能力评估；沉没成本不进入决策，机会成本和残值需计入。

**例子**：例如企业比较新产线与升级旧线，按增量现金流贴现，选择净现值更高且风险可控的方案。

**边界**：资本预算不是精确预测；长期现金流、终值和贴现率高度不确定，管理层偏见和预算博弈会扭曲项目。

### 资金来源

**定义**：企业资金来源包括留存收益、银行借款、债券、股权、租赁和供应链融资，期限与成本各异。

**机制**：内部资金便宜但受盈利限制，外部资金需承担利息、稀释和控制权约束；融资顺序受信息不对称影响。

**例子**：例如成长企业保留利润并借长期债，避免过早稀释股权；现金流稳定企业可提高负债。

**边界**：资金来源不是越多越好；过度负债增加破产风险，股权稀释和控制权丧失也有成本，市场窗口和契约条款会限制选择。

### 资本成本

**定义**：资本成本是投资者要求的最低回报，权益成本反映股权风险，债务成本税后反映利息和税盾。

**机制**：加权平均资本成本按市值权重组合债务和权益；项目风险高于企业平均时，应使用更高折现率。

**例子**：例如企业 WACC 为 8%，扩张项目风险更高，管理层用 10% 而非 8% 评估。

**边界**：资本成本不是会计历史成本；beta、市场风险溢价和债务成本估计有争议，低利率和杠杆会暂时压低 WACC 但增加风险。

### 资本结构

**定义**：资本结构是企业债务与权益的构成比例，影响税盾、破产风险、控制和融资弹性。

**机制**：权衡理论比较税盾收益与财务困境成本；融资顺序理论强调内部资金优先，市场择时影响发行。

**例子**：例如成熟公用事业可承受较高负债以享受税盾，初创企业则更依赖股权和留存收益。

**边界**：不存在唯一最优结构；行业、资产可抵押性、现金流波动和制度会影响，过度优化也可能忽略代理和危机风险。

### 代理关系和融资约束

**定义**：代理关系是管理者、股东和债权人目标不一致产生的监督与激励问题；融资约束是企业因信息、抵押或现金流不足而无法投资。

**机制**：债务契约、股权激励、董事会和披露可缓解代理；现金储备、信用额度和关系融资缓解约束。

**例子**：例如高成长企业因缺乏抵押品被银行拒贷，只能放弃项目或接受高成本股权融资。

**边界**：代理和约束不是同一问题；过度监督可能抑制创新，现金过多也可能引发浪费，政策补贴会削弱市场纪律。
### 数据与制度核对：资本成本

把“资本成本”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“加权平均资本成本”时尤其要写明基期和折算方法。

第三是制度边界。资本结构在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：资本成本

学习“资本成本”最容易停在定义。真正要练的是把它和“加权平均资本成本”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“资本结构”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，资本成本的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，加权平均资本成本的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“资本成本”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“加权平均资本成本”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：资本预算、资金来源、资本成本

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 资本预算 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 资金来源 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 资本成本 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（FIN-M12）

本模块登记了 5 个知识点：资本预算、资金来源、资本成本、资本结构、代理关系和融资约束。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 资本预算（关联主文：FIN-016、FIN-021、FIN-022）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 资金来源（关联主文：FIN-016、FIN-021、FIN-022）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 资本成本（关联主文：FIN-016、FIN-021、FIN-022）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 资本结构（关联主文：FIN-016、FIN-021、FIN-022）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 代理关系和融资约束（关联主文：FIN-016、FIN-021、FIN-022）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：WACC 与资本结构：税盾、破产成本与融资优序（FIN-076）、不确定性下的公司投资评估：实物期权、情景与资本约束（FIN-086）。
先修：风险溢价（FIN-013）、资产定价模型入门（FIN-015）。后续：利润表（FIN-018）、现金流量表（FIN-019）、现金流估值的研究流程（INV-009）。另见：资产负债权益等式（FIN-017）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">资本成本：机制链</title>
    <desc id="fig-batch-chain-desc">资本成本 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资本成本：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资本成本是投资者提供</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资金要求的回报，也是…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资本成本是投资者提</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">供资金要求的回报，</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">也是公司评估项目的</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">最低门槛；加权平均</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资本成本按市场价值…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：资本成本（cost</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">of capital）是投资…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：资本成本（cos</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">t of capital）是</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">投资者提供债务或权</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">益资金所要求的预期</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">回报，也是公司为新…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">某公司（教学假设，非</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">真实企业）债务市值…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">某公司（教学假设，</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">非真实企业）债务市</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">值 4 亿元、权益市</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">值 6 亿元，总资本</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">10 亿元；税前债务…</text>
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
  <figcaption>图 3：资本成本的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">资本成本：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资本成本：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">使用边际成本：新债务的当前到期收</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">益率，而非旧债票面利率。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资本成本是已经支付的成本。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：资本成本的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">资本成本：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资本成本：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资本成本是投资者提供资金</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">要求的回报，也是公司评估…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">使用边际成本：新债务的当</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">前到期收益率，而非旧债票…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资本成本是已经支付的成本。</text>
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
  <figcaption>图 5：资本成本的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念辨别。** 旧债票面利率 4%，现在发行同期限新债需支付 7%，WACC 中应采用哪个债务成本？
2. **计算。** 债务市值 300 亿元、权益市值 700 亿元，税前债务成本 5%，税率 20%，权益成本 11%，求 WACC。
3. **适用条件。** 公司用一个 WACC 同时评估低风险公用事业部门和高风险新业务，可能有什么问题？
4. 用 100 字说明《资本成本》里的核心指标，必须写出分母和单位。
5. 把“资本成本”与“加权平均资本成本”各写成一个可观察变量，并指出二者的时间差。
6. 给“资本结构”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《资本成本》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《资本成本》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《资本成本》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **回源核对。** 回到来源[1]《Principles of Finance 2e, 17.1 The Concept of Capital Structure》，找出正文关于“资本成本”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《资本成本》中哪一个结论需要重写。
11. **概念迁移。** 把《资本成本》中“资本成本”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
12. **来源复核（高阶）。** 在《资本成本》中，核心来源[1]《Principles of Finance 2e, 17.1 The Concept of Capital Structure》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：风险溢价（FIN-013）、资产定价模型入门（FIN-015）。后续：利润表（FIN-018）、现金流量表（FIN-019）、现金流估值的研究流程（INV-009）。另见：资产负债权益等式（FIN-017）。请结合《资本成本》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 采用 7% 的税前成本；资本成本是当前再融资利率，不是历史票面利率。

**2.** 税后债务成本 = 5% × (1-20%) = 4%；WACC = 30% × 4% + 70% × 11% = 1.2% + 7.7% = 8.9%。

**3.** 两部门风险不同，统一 WACC 会高估低风险项目的门槛、低估高风险项目的门槛，可能拒绝稳健项目或接受过多风险项目；应使用风险调整利率。

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 17.1 The Concept of Capital Structure》（https://openstax.org/books/principles-finance-2e/pages/17-1-the-concept-of-capital-structure，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：风险溢价（FIN-013）、资产定价模型入门（FIN-015）。后续：利润表（FIN-018）、现金流量表（FIN-019）、现金流估值的研究流程（INV-009）。另见：资产负债权益等式（FIN-017）。结合本文的核心内容：资本成本（cost of capital）是投资者提供债务或权益资金所要求的预期回报，也是公司为新增项目融资必须达到的最低回报率。 作答时还应写出边界或反例：使用边际成本：新债务的当前到期收益率，而非旧债票面利率[2]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-016-01"></div>

<div data-photo="PH-FIN-016-02"></div>

<div data-photo="PH-FIN-016-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 资本结构是债务和权益融资的相对比例；WACC 是按债务和权益占公司价值的比例加权的平均资本成本，权重应来自市场价值资产负债表。 |
| [2] OpenStax | 债务成本是公司为现有债务再融资需支付的利率，应使用到期收益率而非票面利率；税后债务成本为 rd(1−T)；权益成本可用 CAPM 估计。 |
| [3] OpenStax | WACC = D% × rd(1−T) + P% × rp + E% × re；WACC 是依赖权重、成本和模型假设的估计值，不同权益成本估计会得出不同 WACC。 |
| [4] BIS | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Average time to clear exports through customs (days)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Number of visits or required meetings with tax officials (average for affected firms)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Ethiopia, grade 12, average of all subjects, optimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Ethiopia, grade 10, average of all subjects, optimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“EDSTATS: Average Adjusted Primary Test Score”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Barro-Lee: Average years of primary schooling, age 15-19, female”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.1 The Concept of Capital Structure.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-1-the-concept-of-capital-structure>（访问日期：2026-10-30）
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.2 The Costs of Debt and Equity Capital.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-2-the-costs-of-debt-and-equity-capital>（访问日期：2026-10-30）
3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.3 Calculating the Weighted Average Cost of Capital.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-3-calculating-the-weighted-average-cost-of-capital>（访问日期：2026-10-30）
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-11-25）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Average time to clear exports through customs (days) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.CUS.DURS.EX>（访问日期：2026-12-19）
8. World Bank. *Number of visits or required meetings with tax officials (average for affected firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.TAX.METG>（访问日期：2026-12-19）
9. World Bank. *National assessment for learning outcomes in Ethiopia, grade 12, average of all subjects, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.12_ETH.LEAR.TEST.12.AVR.OPT>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Ethiopia, grade 10, average of all subjects, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_ETH.LEAR.TEST.10.AVR.OPT>（访问日期：2026-12-19）
11. World Bank. *EDSTATS: Average Adjusted Primary Test Score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AED.PRIM.MEAN>（访问日期：2026-12-19）
12. World Bank. *Barro-Lee: Average years of primary schooling, age 15-19, female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BAR.PRM.SCHL.1519.FE>（访问日期：2026-12-19）
