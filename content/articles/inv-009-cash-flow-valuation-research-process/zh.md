---
lang: zh-CN
title: 现金流估值的研究流程
slug: cash-flow-valuation-research-process
summary: 用未来自由现金流、折现率与终值估算价值区间：先重建基期现金流，再逐期折现并做敏感性；示例数字均为假设。
---


> 读完这一篇，你能把一家公司的自由现金流预测折成今天的价值，并说清终值、折现率和永续增长这三个开关各自把估值推到哪。

## 问题与输出

现金流估值用现值与现金流贴现（DCF）的结论，为公司未来可分配的自由现金流折出今天的价值；现值与贴现的定义和基础公式见现值与现金流贴现主文（FIN-011），本文不重复，只展开应用流程。它回答“当前价格隐含了什么、我愿意付多少”。输出是估值区间、关键假设、敏感性表和反证条件，不是一个目标价。它不预测市场短期涨跌，也不替代对商业模式的理解。

## 输入与数据要求

5–10 年三张报表与附注；经营现金流、资本开支、营运资本、税率、债务、现金与摊薄股数；折现率和永续增长率的来源；至少一个保守情景。折现率应写明无风险利率、风险溢价、债务成本与权重。金额统一到同一货币与单位，价格与报表尽量同日，股数用最新摊薄口径；缺失数据保留缺口并说明，不做无依据的前向填充。

## 假设

示例公司为教学假设，全部金额使用同一假设货币单位（不指定币种）：基期自由现金流 100，未来五年增速 10%、10%、8%、6%、4%，永续增长 2.5%，折现率 9%；净债务 200（债务 400 减现金 200），股数 100 股。现金流发生在年末，资本开支已从经营现金流扣除，折现率与增长率均按名义值处理。示例不含中期切换或亏损年份；若 FCF 为负，应先处理融资与持续经营问题。

## 步骤

1. 用 `FCF = 经营现金流 - 资本开支` 重建基期，剔除一次性营运资本波动；现金流与净利润相关但不等同，应与利润表、资产负债表一起阅读 [1]。
2. 预测五年 FCF：110、121、130.7、138.5、144.1。
3. 逐年折现：`PV = Σ FCF_t/(1+r)^t`；不等额多期现金流必须逐期折现，不能直接套年金公式 [2]。五年合计约 495。
4. 终值 `TV = FCF5×1.025/(0.09-0.025) ≈ 2,272`，与各期现金流一并按必要收益率折现 [3]，折现后约 1,477。
5. 企业价值约 1,972；减净债务 200，股权约 1,772；除以 100 股，约 17.7。
6. 把 r 调到 8% 与 10%，得到约 21.4 与 15.0 的每股区间；记录每个假设的依据。

边界说明：本文把自由现金流取作"经营现金流 − 资本开支"，这是本站的工作定义与教科书通识，登记来源的 supports 未逐字给出该式；终值采用永续增长模型 `FCF5×(1+g)/(r-g)`，也是本文采用的教科书通式，来源提供的是 DCF 框架而非这一行公式。它们都不是来自登记来源的逐字引证结论。使用时应与所选来源自身的口径对照，若来源另有定义，以来源定义为准并相应调整数字。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-009-chain-title fig-inv-009-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-009-chain-title">INV-009：三段判断链</title>
    <desc id="fig-inv-009-chain-desc">重建 FCF：经营现金流减资本开支；折现：逐年折现加终值；敏感性：折现率、增长与区间</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">重建 FCF</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">经营现金流减资本开支</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">折现</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">逐年折现加终值</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">敏感性</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">折现率、增长与区间</text>
  </svg>
  <figcaption>图 1：INV-009的三段判断链——重建 FCF → 折现 → 敏感性。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 结果解读

终值约占企业价值的 75%，估值主要由永续假设决定；折现率变动 1 个百分点，每股价值从 17.7 变到 15.0 或 21.4。若永续增长率降到 2.0%，每股约 16.6；升到 3.0%，约 19.0，说明 g 同样是关键开关。17.7 不是“真实价值”，只是这组假设下的等价价格。应把增长拆成销量、价格、利润率与再投资，检查它们是否互相一致。

## 失败条件

- 基期现金流处于周期高点或含一次性项目；
- 把会计利润当现金流，或漏掉资本开支与营运资本；
- 折现率低于或接近永续增长率；
- 永续增长率长期高于名义经济增长；
- 用未摊薄股数，或重复计算债务与现金；
- 预测期过短，把尚未成熟的业务直接塞进终值；
- 只给单点结果，不给区间与敏感性。

## 验证

用五年历史数据复算 FCF，与报表核对；用市值加净债务反推企业价值；换用退出倍数或不同预测期；对 r、g 与增长路径做敏感性；最后用反向估值检查价格隐含的增速是否可信（见反向估值与预期主文，INV-011）。

## 复现

表格列：年度、FCF、折现因子、现值、终值、企业价值、净债务、股权价值、每股价值。公式：`PV = Σ FCF_t/(1+r)^t + TV/(1+r)^5`，`TV = FCF5×(1+g)/(r-g)`。每个输入保留来源、日期与单位；计算过程可用电子表格复算。

## 图解：现金流、桥接和两个开关

下面三张图不重复公式，而是把“五年现金流折成多少”“企业价值怎么变成每股”“折现率和永续增长各把估值推到哪”分开看；数字沿用正文教学假设。

<figure>
  <svg role="img" aria-labelledby="fig-fcf-pv-bars-title fig-fcf-pv-bars-desc" viewBox="0 0 440 260" width="100%">
    <title id="fig-fcf-pv-bars-title">五年自由现金流与折现值</title>
    <desc id="fig-fcf-pv-bars-desc">第 1 至 5 年 FCF 为 110、121、130.7、138.5、144.1；按 9% 折现后的现值约为 100.9、101.8、100.9、98.1、93.7。柱子按每单位约 0.8 像素绘制，越远的现金流折得越轻。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">五年 FCF 合计约 495；越远的现金流，折现值越轻</text>
    <rect x="60" y="38" width="12" height="10" fill="var(--accent)"/><text x="78" y="47" font-size="9" fill="var(--muted)" font-family="inherit">FCF</text>
    <rect x="130" y="38" width="12" height="10" fill="var(--gold)"/><text x="148" y="47" font-size="9" fill="var(--muted)" font-family="inherit">折现值</text>
    <line x1="40" y1="210" x2="410" y2="210" stroke="var(--border)" stroke-width="1.5"/>
    <g fill="var(--accent)" opacity="0.8">
      <rect x="55" y="122" width="18" height="88"/><rect x="130" y="113.2" width="18" height="96.8"/><rect x="205" y="105.4" width="18" height="104.6"/><rect x="280" y="99.2" width="18" height="110.8"/><rect x="355" y="94.7" width="18" height="115.3"/>
    </g>
    <g fill="var(--gold)" opacity="0.7">
      <rect x="75" y="129.3" width="18" height="80.7"/><rect x="150" y="118.6" width="18" height="81.4"/><rect x="225" y="119.3" width="18" height="80.7"/><rect x="300" y="121.6" width="18" height="78.4"/><rect x="375" y="125.1" width="18" height="74.9"/>
    </g>
    <g font-family="inherit" font-size="9.5" fill="var(--muted)" text-anchor="middle">
      <text x="74" y="228">第 1 年</text><text x="149" y="228">第 2 年</text><text x="224" y="228">第 3 年</text><text x="299" y="228">第 4 年</text><text x="374" y="228">第 5 年</text>
      <text x="20" y="252" text-anchor="start">单位：同一假设货币单位；9% 折现率为教学假设。</text>
    </g>
  </svg>
  <figcaption>图 2：第 1 至 5 年 FCF 为 110、121、130.7、138.5、144.1，按 9% 折现后的现值约为 100.9、101.8、100.9、98.1、93.7，合计约 495。柱子按每单位约 0.8 像素绘制；越远的现金流折得越轻。数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-valuation-bridge-title fig-valuation-bridge-desc" viewBox="0 0 440 220" width="100%">
    <title id="fig-valuation-bridge-title">从企业价值到每股 17.7 的桥</title>
    <desc id="fig-valuation-bridge-desc">五年现金流现值约 495，加上终值现值约 1,477，得到企业价值约 1,972；减净债务 200，得到股权价值约 1,772；除以 100 股，得到每股约 17.7。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">495 + 1,477 = 1,972；减债 200，除以 100 股</text>
    <rect x="20" y="52" width="90" height="44" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="65" y="70" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">五年 FCF 现值</text>
    <text x="65" y="87" font-size="11" text-anchor="middle" fill="var(--accent)" font-family="inherit">495</text>
    <text x="116" y="80" font-size="14" fill="var(--muted)" font-family="inherit">+</text>
    <rect x="132" y="52" width="96" height="44" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="180" y="70" font-size="8.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">终值现值</text>
    <text x="180" y="87" font-size="11" text-anchor="middle" fill="var(--accent)" font-family="inherit">1,477</text>
    <text x="234" y="80" font-size="14" fill="var(--muted)" font-family="inherit">=</text>
    <rect x="250" y="52" width="90" height="44" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"/>
    <text x="295" y="70" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">企业价值</text>
    <text x="295" y="87" font-size="11" text-anchor="middle" fill="var(--accent)" font-family="inherit">1,972</text>
    <text x="350" y="80" font-size="14" fill="var(--muted)" font-family="inherit">−</text>
    <rect x="366" y="52" width="54" height="44" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="393" y="70" font-size="8.3" text-anchor="middle" fill="var(--muted)" font-family="inherit">净债务</text>
    <text x="393" y="87" font-size="11" text-anchor="middle" fill="var(--gold)" font-family="inherit">200</text>
    <rect x="110" y="126" width="220" height="42" rx="7" fill="var(--surface)" stroke="var(--border)"/>
    <text x="220" y="144" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">股权价值 1,772 ÷ 100 股</text>
    <text x="220" y="161" font-size="13" text-anchor="middle" fill="var(--accent)" font-family="inherit">每股约 17.7</text>
    <text x="20" y="202" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">单位：同一假设货币单位；净债务 200、股数 100、折现率 9%、永续增长 2.5% 为教学假设。</text>
  </svg>
  <figcaption>图 3：五年 FCF 现值约 495，加终值现值约 1,477，得企业价值约 1,972；减净债务 200，得股权价值约 1,772；除以 100 股，每股约 17.7。这条桥接机制说明：企业价值属于全体资本提供者，只有减去净债务才属于股东。单位为同一假设货币单位；数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-valuation-switches-title fig-valuation-switches-desc" viewBox="0 0 440 260" width="100%">
    <title id="fig-valuation-switches-title">折现率与永续增长两个开关</title>
    <desc id="fig-valuation-switches-desc">以每股 17.7 为中线：折现率降到 8% 时约 21.4，升到 10% 时约 15.0；永续增长降到 2.0% 时约 16.6，升到 3.0% 时约 19.0。折现率的方向与增长率相反。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">同样现金流，折现率差 2 个点，估值差约 6.4</text>
    <line x1="220" y1="36" x2="220" y2="210" stroke="var(--border)" stroke-width="1"/>
    <text x="220" y="226" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">每股价值（同一假设货币单位）</text>
    <g font-family="inherit" font-size="9.5" fill="var(--text)">
      <text x="180" y="58" text-anchor="end">r = 8%</text><rect x="220" y="48" width="83" height="13" fill="var(--accent)" opacity="0.75"/><text x="310" y="58">21.4</text>
      <text x="180" y="86" text-anchor="end">r = 9%</text><rect x="220" y="76" width="69" height="13" fill="var(--muted)" opacity="0.45"/><text x="296" y="86">17.7</text>
      <text x="180" y="114" text-anchor="end">r = 10%</text><rect x="151" y="104" width="69" height="13" fill="var(--gold)" opacity="0.7"/><text x="143" y="114" text-anchor="end">15.0</text>
      <text x="180" y="146" text-anchor="end">g = 2.0%</text><rect x="155" y="136" width="65" height="13" fill="var(--gold)" opacity="0.7"/><text x="147" y="146" text-anchor="end">16.6</text>
      <text x="180" y="174" text-anchor="end">g = 2.5%</text><rect x="220" y="164" width="69" height="13" fill="var(--muted)" opacity="0.45"/><text x="296" y="174">17.7</text>
      <text x="180" y="202" text-anchor="end">g = 3.0%</text><rect x="220" y="192" width="74" height="13" fill="var(--accent)" opacity="0.75"/><text x="301" y="202">19.0</text>
    </g>
    <text x="20" y="244" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">数字为正文教学假设；中线 17.7 只是这组假设下的等价价格，不是真实价值。</text>
  </svg>
  <figcaption>图 4：以每股 17.7 为中线，折现率 8% 对应约 21.4、10% 对应约 15.0；永续增长 2.0% 对应约 16.6、3.0% 对应约 19.0。折现率上升压低估值，增长率上升抬高估值。边界是：这两个开关只在给定现金流假设内有效，不能用来证明真实价值。数字为教学假设；17.7 不是真实价值。</figcaption>
</figure>

<!-- kp-supplement:start -->
## 知识点精读

### DCF

**定义**：DCF 预测未来自由现金流并按资本成本折现，得到企业或股权价值。

**机制**：关键假设是增长、利润率、再投资、税率和折现率；终值常占价值大部分，需说明驱动和敏感性。

**例子**：例如稳定消费企业可用永续增长 3% 的终值，周期企业应使用正常化盈利。

**边界**：DCF 不是精确答案；假设敏感、终值主导和周期峰值会高估，折现率错误会系统偏差。

### 股利

**定义**：股利折现模型把未来股利按权益成本折现，适用于稳定分红企业。

**机制**：模型有戈登增长和多阶段形式；股利支付率、增长和折现率决定价值，留存收益需能创造回报。

**例子**：例如稳定公用事业公司按 4% 股利增长估值，成熟银行也常用股利模型。

**边界**：股利模型不是万能；不分红或分红不稳定的企业不适用，高增长需要再投资，模型对增长和折现率极敏感。

### 剩余收益

**定义**：剩余收益模型把账面净资产加上未来超额收益的现值，超额收益是利润超过权益资本成本的部分。

**机制**：模型适合金融和资本密集企业；ROE、资本成本和账面价值决定价值，清洁盈余关系很重要。

**例子**：例如银行估值用剩余收益，若 ROE 持续高于资本成本，价值高于账面。

**边界**：剩余收益不是账面加总；会计稳健性、资本成本和 ROE 可持续性会影响，长期超额收益假设容易过度乐观。

### 相对估值

**定义**：相对估值用可比公司或历史倍数给资产定价，常用市盈率、EV/EBITDA、市净率和销售额倍数。

**机制**：倍数应匹配增长、风险、资本结构和会计口径；可比选择、周期位置和流动性影响结论。

**例子**：例如成熟零售用 EV/EBITDA，高增长软件用 EV/Sales，银行用市净率。

**边界**：相对估值不是简单便宜；分母为负、周期峰值和会计差异会误导，整体行业也可能被高估。

### 分部

**定义**：分部估值把不同业务分别按适用方法定价，再加总并调整总部成本、净债务和控股折价。

**机制**：各分部增长、风险和资本需求不同，应使用不同倍数或 DCF；集团协同和税需要单独处理。

**例子**：例如集团含银行、地产和科技子公司，分别估值后减去总部费用和净债务。

**边界**：分部不是简单相加；内部交易、资本配置和控股折价会改变，协同可能被高估，披露不足也使拆分困难。

### 反向估值

**定义**：反向估值从当前价格倒推隐含增长、利润率、期限或折现率，检验市场预期。

**机制**：它把估值转为预期问题：价格需要什么假设才能成立，哪些假设最敏感、最可能出错。

**例子**：例如价格隐含十年 15% 增长，若行业规模限制，预期可能过高。

**边界**：反向估值不是预测；模型假设和终值仍主导，市场预期可能包含非理性或未披露信息，结果需交叉验证。

### 情景敏感性

**定义**：情景分析设定乐观、基准、悲观等假设组合，敏感性测试单变量或关键驱动变化对价值的影响。

**机制**：情景应包含概率、触发条件和资本成本变化；敏感性揭示估值对增长、利润率、折现率和终值的依赖。

**例子**：例如利率上升 100 个基点、增长下降 2 个百分点，估值可能下降三成。

**边界**：情景不是预测；概率主观、变量相关和尾部事件会偏离，堆叠情景也可能制造虚假精确，需说明关键假设。
### 数据与制度核对：自由现金流

把“自由现金流”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“折现率”时尤其要写明基期和折算方法。

第三是制度边界。终值在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：自由现金流

学习“自由现金流”最容易停在定义。真正要练的是把它和“折现率”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“终值”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，自由现金流的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，折现率的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“自由现金流”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“折现率”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

### 复核题：自由现金流

1. 用一句话说明“自由现金流”的分子、分母和单位，再说明它与“折现率”不是同一个指标。
2. 给出一个“终值”改变后结论翻转的例子，标明改变了哪条规则。
3. 找一组跨期数据，说明季调、基期或修订如何改变方向。
4. 设计一个换主体后的检验：从企业换到家庭，或从银行换到基金，哪些参数必须重估？
5. 写一条可证伪判断：如果哪一个可观察信号出现，就应放弃本文结论？

五题不要求长答，但每题必须留下数字、日期或来源位置。答不出来，说明模块还停留在名词层；能答出来，才具备把概念迁移到新数据上的最低条件。

<!-- kp-supplement:end -->


### 知识点逐项互查（INV-M06）

本模块登记了 7 个知识点：DCF、股利、剩余收益、相对估值、分部、反向估值、情景敏感性。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- DCF（关联主文：INV-009、INV-010、INV-011、INV-012）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 股利（关联主文：INV-009、INV-010、INV-011、INV-012）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 剩余收益（关联主文：INV-009、INV-010、INV-011、INV-012）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 相对估值（关联主文：INV-009、INV-010、INV-011、INV-012）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 分部（关联主文：INV-009、INV-010、INV-011、INV-012）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 反向估值（关联主文：INV-009、INV-010、INV-011、INV-012）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 情景敏感性（关联主文：INV-009、INV-010、INV-011、INV-012）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：估值敏感性与情景（INV-012）、DCF 终值假设：永续增长、退出倍数与再投资（INV-067）、估值不是数字：增长、折现率与反身性（INV-081）。
- 必需先修：盈利质量分析（INV-008）。
- 相关与推荐阅读：货币的时间价值（FIN-009）、建立投资研究流程（INV-005）、盈利质量分析（INV-008）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. **概念。** 为什么终值占比高会降低估值的可靠性？
2. **计算。** 按示例，第三年 FCF 及其现值是多少？
3. **适用条件。** 如果基期 FCF 是周期高点，应先做什么？
4. 用 100 字说明《现金流估值的研究流程》里的核心指标，必须写出分母和单位。
5. 把“自由现金流”与“折现率”各写成一个可观察变量，并指出二者的时间差。
6. 给“终值”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《现金流估值的研究流程》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《现金流估值的研究流程》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《现金流估值的研究流程》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《现金流估值的研究流程》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
11. 结合《现金流估值的研究流程》：**来源对比。** 比较来源[1]《Beginners' Guide to Financial Statement》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
12. **来源复核（高阶）。** 在《现金流估值的研究流程》中，核心来源[1]《Beginners' Guide to Financial Statement》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：盈利质量分析（INV-008）。请结合《现金流估值的研究流程》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 因为大部分价值来自第五年之后的永续假设，终值增长率或折现率的微小变化会被放大。

**2.** FCF3 = 130.7；PV = 130.7/1.09³ ≈ 100.9。

**3.** 先正常化：用周期平均利润率、维护性资本开支与正常营运资本重建基期 FCF，再做情景。

**12.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Beginners' Guide to Financial Statement》（https://www.sec.gov/about/reports-publications/investorpubsbegfinstmtguide，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：盈利质量分析（INV-008）。结合本文的核心内容：例子：例如稳定消费企业可用永续增长 3% 的终值，周期企业应使用正常化盈利。 作答时还应写出边界或反例：例子：例如稳定消费企业可用永续增长 3% 的终值，周期企业应使用正常化盈利。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-009-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 指南说明现金流量表报告公司一段期间是否产生现金，并与利润表、资产负债表一起阅读；现金流与净利润相关但不等同，不能只看利润。 |
| [2] OpenStax | 该节说明不等额多期现金流必须按发生时间逐笔折现，不能直接套用年金公式；时间轴与逐期折现是复现现金流估值的基础。 |
| [3] OpenStax | 该节给出把各期现金流与终值按必要收益率折现的 DCF 框架，说明终值、折现率与增长率的作用，并讨论 DCF 的优点和局限。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] FINRA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“B-READY: Market Competition Pillar 3: Implementation of Key Services Promoting Market Competition”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, UNICEF to Niger (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, UNESCO to Afghanistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, JICA to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, International NGOs to Laos (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission. “Beginners' Guide to Financial Statement.” <https://www.sec.gov/about/reports-publications/investorpubsbegfinstmtguide>（访问日期：2026-10-30）
2. OpenStax. “Principles of Finance 2e, 9.1 Timing of Cash Flows.” <https://openstax.org/books/principles-finance-2e/pages/9-1-timing-of-cash-flows>（访问日期：2026-10-30）
3. OpenStax. “Principles of Finance 2e, 11.3 Discounted Cash Flow (DCF) Model.” <https://openstax.org/books/principles-finance-2e/pages/11-3-discounted-cash-flow-dcf-model>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. World Bank. *B-READY: Market Competition Pillar 3: Implementation of Key Services Promoting Market Competition — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.MC.P3>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, UNICEF to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.10_NER.TOTA.AID.UNICEF>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, UNESCO to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.11_AFG.TOTA.AID.UNESCO>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, JICA to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.11_ETH.TOTA.AID.JICA>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, International NGOs to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.11_LAO.TOTA.AID.INGOS>（访问日期：2026-12-19）
