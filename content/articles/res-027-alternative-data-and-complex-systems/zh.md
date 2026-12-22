---
lang: zh-CN
title: "另类数据与复杂系统"
slug: alternative-data-and-complex-systems
summary: "另类数据与复杂系统扩展了可观察范围，也放大了代表性、许可与识别问题；方法的价值在于把限制写清楚。"
---


## 问题

**另类数据与复杂系统**（alternative data and complex systems）要解决的是：当数据来自卫星、文本、交易记录、传感器或网络时，怎样判断它能否代表目标总体、是否合法可用，以及复杂系统中的网络、反馈与模拟能否支持因果或预测结论。方法的价值在于把限制写清楚，而不是把数据量当成真理[1][3][5][6]。

## 输入

**输入**（inputs）包括：数据来源与采集机制、覆盖人群与时间、缺失机制、许可与隐私约束、空间与网络结构、模拟参数。另类数据常是**非概率样本**（non-probability sample）：样本由平台、设备或行为选择产生，并非随机抽取[3]。

## 假设

**假设**（assumptions）包括：样本对目标总体具有代表性；缺失不是系统性的；采集机制不改变被观察行为；许可允许用于当前目的；网络或模拟的参数可识别。**选择偏差**（selection bias）会在样本进入机制与目标变量相关时出现，简单加权不一定能修复。

**隐私与许可**（privacy and licensing）属于数据可用性的一部分，不是合规附件：没有合法授权，再好的分析也不能使用；没有隐私保护，数据可能伤害被观察者[2][4]。

## 步骤

**步骤**（steps）可以归为四组动作：定问题（目标总体与分析问题）；查覆盖（采集机制、许可与隐私）；处理缺失与结构（缺失机制、选择偏差、网络结构）；外部验证（换时间、地区与来源，并报告不确定性）[3][5][6]。

示例：一份来自某城市共享单车的骑行数据，覆盖该市 60% 的运营区域，但缺少郊区与老年用户；若用它推断全市出行需求，必须先说明覆盖偏差，并用交通调查或人口数据交叉校验。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-res-027-chain-title fig-res-027-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-res-027-chain-title">另类数据与复杂系统：三段判断链</title>
    <desc id="fig-res-027-chain-desc">定问题：数据要回答什么；处理缺失：非概率样本与网络结构；外部验证：换时间、地区与来源</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">定问题</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">数据要回答什么</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">处理缺失</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">非概率样本与网络结构</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">外部验证</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">换时间、地区与来源</text>
  </svg>
  <figcaption>图 1：另类数据与复杂系统的三段判断链——定问题 → 处理缺失 → 外部验证。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure id="figure-coverage-gap">
  <svg role="img" aria-labelledby="fig-coverage-title fig-coverage-desc" viewBox="0 0 420 200" width="100%">
    <title id="fig-coverage-title">覆盖 60% 不等于随机抽样 60%</title>
    <desc id="fig-coverage-desc">一条百分比横条：左侧百分之六十标为已覆盖的运营区域，右侧百分之四十标为未覆盖的郊区与老年用户等；未覆盖部分不是随机缺失。</desc>
    <line x1="60" y1="110" x2="380" y2="110" stroke="var(--border)" stroke-width="2"></line>
    <rect x="60" y="80" width="192" height="30" fill="var(--accent)" opacity="0.75"></rect>
    <rect x="252" y="80" width="128" height="30" fill="var(--muted)" opacity="0.35"></rect>
    <g fill="var(--text)" font-size="11" font-family="inherit">
      <text x="72" y="100">已覆盖 60%</text>
      <text x="260" y="100">未覆盖 40%</text>
      <text x="60" y="64">运营区域按覆盖状态拆分</text>
      <text x="60" y="140">未覆盖部分包含郊区、老年用户等，行为可能与覆盖区不同；</text>
      <text x="60" y="158">不能把 12 万 / 0.6 当成全市真值，只能作为一个情景。</text>
    </g>
  </svg>
  <figcaption>图 2：覆盖区占 60%、未覆盖区占 40% 的示意。未覆盖部分不是随机缺失；若其出行行为不同，按 100/60 简单放大会系统性高估或低估，需用外部数据校验并报告区间。</figcaption>
</figure>

一个覆盖算例：某城市共享单车数据在覆盖区内记录 12 万次骑行，覆盖区占运营区域 60%。若直接按 12 万/0.6 推算全市，会得到 20 万次；但未覆盖的郊区与老年用户可能骑行更少，真实总量也许只有 18 万次。20 万与 18 万的差不是小数，而是把“未覆盖部分与覆盖部分相同”这个未经检验的假设硬塞进了结果。更稳妥的做法是用交通调查、公交刷卡或手机信令做外部校验，并报告区间。

## 结果解读

**结果解读**（interpreting results）要区分描述、相关与因果：网络中心性高不等于因果影响大；模拟结果依赖参数与边界；多源测量不一致时，要报告差异而不是取平均掩盖。**复杂系统**（complex systems）中的反馈与非线性会让线性外推失效，解读要给出条件与时间尺度[5][6]。

## 失败条件

**失败条件**（failure conditions）包括：样本不代表目标总体；缺失非随机；采集机制改变行为；许可不允许当前用途；网络边的定义错误；模拟参数不可识别或校准数据不足；多源测量口径冲突。失败往往在数据进入模型之前就已发生[4][5][6]。

## 复现与验证

**复现与验证**（reproduction）要求保存数据许可、采集时间、清洗规则、网络构建代码与模拟参数；用独立数据源做外部验证；报告隐私处理与访问控制。没有许可与隐私记录的“复现”不完整[1][2][4][6]。

<!-- kp-supplement:start -->
## 知识点精读

### 代表性

**定义**：代表性是样本在关键特征上反映总体，使样本结论可推广。

**机制**：代表性取决于抽样框、覆盖、响应和特征分布；加权和分层可改善，但不能修复缺失总体。

**例子**：例如用全国分层样本研究收入，需覆盖城乡、行业和年龄。

**边界**：代表性不是样本大；大样本若有覆盖偏差仍不代表性，网络样本和自愿响应会偏，特征选择也影响可比性。

### 选择偏差

**定义**：选择偏差是进入样本的机制与总体不同，导致估计偏离，如幸存者、自选择、非响应和覆盖不足。

**机制**：选择偏差来自样本定义、参与激励和数据可得性；可通过设计、加权、heckman 或边界分析缓解。

**例子**：例如只调查主动回应者，或只用存活基金，样本系统性偏乐观。

**边界**：选择偏差不是随机误差；它不会随样本增大消失，加权依赖正确模型，未观测选择难以修正，结论外推需谨慎。

### 隐私许可

**定义**：隐私许可是收集、使用和共享个人数据时尊重个人权利、知情同意和法律许可。

**机制**：隐私通过最小化、匿名化、聚合、访问控制和合规审查保护；许可涉及数据授权、二次使用和跨境传输。

**例子**：例如研究使用去标识化数据并取得同意，遵守个人信息保护法。

**边界**：隐私不是删除姓名；准标识符可重识别，聚合也可能泄露，同意范围和二次使用常被忽略，合规不等于伦理充分。

### 空间网络

**定义**：空间数据带地理位置和邻接关系，网络数据带节点和边，二者都有依赖结构，普通独立抽样假设常不成立。

**机制**：空间自相关、网络同质性和聚类使有效样本量下降；需空间模型、聚类标准误或网络抽样。

**例子**：例如邻近地区房价相关，社交网络中的行为会传染，个体并非独立。

**边界**：空间网络不是普通表格；边界、距离和网络定义影响结果，隐私和覆盖也复杂，忽略依赖会低估标准误和因果偏差。

### 模拟和多源测量

**定义**：模拟是用模型生成数据检验方法，多源测量是用不同来源测量同一概念以交叉验证。

**机制**：模拟可控制机制和极端情景，但需说明假设；多源测量可评估一致性、偏差和测量误差。

**例子**：例如用模拟数据测试策略在厚尾下的表现，用调查和行政数据交叉验证收入。

**边界**：模拟不是现实；模型假设决定结果，合成数据可能复制偏差；多源也不等于真实，来源相关和口径差异会造成虚假一致。
### 数据与制度核对：另类数据

把“另类数据”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“复杂系统”时尤其要写明基期和折算方法。

第三是制度边界。网络在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：另类数据

学习“另类数据”最容易停在定义。真正要练的是把它和“复杂系统”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“网络”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，另类数据的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，复杂系统的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“另类数据”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“复杂系统”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：代表性、选择偏差、隐私许可

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 代表性 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 选择偏差 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 隐私许可 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（RES-M13）

本模块登记了 5 个知识点：代表性、选择偏差、隐私许可、空间网络、模拟和多源测量。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 代表性（关联主文：RES-027、RES-033、RES-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 选择偏差（关联主文：RES-027、RES-033、RES-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 隐私许可（关联主文：RES-027、RES-033、RES-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 空间网络（关联主文：RES-027、RES-033、RES-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 模拟和多源测量（关联主文：RES-027、RES-033、RES-035）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。


### 知识点互查记录（RES-M13）

复核本模块时，建议按“概念界定、机制链条、边界条件、例子复算、来源核对”五个环节逐项留痕：第1项围绕“代表性”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第2项围绕“选择偏差”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第3项围绕“隐私许可”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第4项围绕“空间网络”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第5项围绕“模拟和多源测量”记录其定义出处、与相邻知识点的联系以及一个可复算例子；并把关联主文（RES-027、RES-033、RES-035、RES-027、RES-033、RES-035）中的同一表述相互对照。若发现口径不一致，应标明差异来自时间范围、样本对象还是指标定义，再决定修改正文还是收窄结论；复核完成后保留记录，供下一次更新按同一路径复查。

## 关联

| 知识 ID | 标题 | 关系 |
| --- | --- | --- |
| RES-007 | 缺失异常与样本选择 | 先修 |
| RES-014 | 控制变量与混杂 | 建议阅读 |
| RES-019 | 事件研究基础 | 建议阅读 |
| RES-024 | 证据等级与研究报告 | 建议阅读 |
- 背景入口：[7][8] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">另类数据与复杂系统：机制链</title>
    <desc id="fig-batch-chain-desc">另类数据与复杂系统 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">另类数据与复杂系统：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">另类数据与复杂系统扩</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">展了可观察范围，也放…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">另类数据与复杂系统</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">扩展了可观察范围，</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">也放大了代表性、许</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可与识别问题；方法</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的价值在于把限制写…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题：另类数据与复杂</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">系统（alternative…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题：另类数据与复</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">杂系统（alternati</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ve data and</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">complex systems）</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">要解决的是：当数据…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">结果解读</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">结果解读（interpret</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ing results）要区分…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">结果解读（interpr</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">eting results）要</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">区分描述、相关与因</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">果：网络中心性高不</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">等于因果影响大；模…</text>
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
  <figcaption>图 3：另类数据与复杂系统的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">另类数据与复杂系统：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">另类数据与复杂系统：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">失败条件（failure conditions）</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">包括：样本不代表目标总体；缺失非</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">随机；采集机制改变行为；许可不允</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">许当前用途；网络边的定义错误；模…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 知识 ID | 标题 | 关系 | |</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">--- | --- | --- | | RES-007</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 缺失异常与样本选择 | 先修 |</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| RES-014 |…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：另类数据与复杂系统的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">另类数据与复杂系统：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">另类数据与复杂系统：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">另类数据与复杂系统扩展了</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可观察范围，也放大了代表…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">失败前提（risk prerequi</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">site）包括：样本不代表目…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 知识 ID | 标题 | 关系 | | ---</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | --- | | RES-007 |…</text>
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
  <figcaption>图 5：另类数据与复杂系统的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 概念辨别：说明非概率样本与随机样本的差别，以及它对推断的影响。
2. 计算或推理：在上例中，若共享单车数据覆盖 60% 区域，剩余 40% 的缺失可能如何影响需求估计？
3. 适用条件：举一个网络中心性高但不具因果影响的例子。
4. **来源复核（高阶）。** 在《另类数据与复杂系统》中，核心来源[1]《NIST Research Data Framework (RDaF), NIST SP 1500-18r2》（National Institute of Standards and Tec…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：| RES-007 | 缺失异常与样本选择 | 先修 |。请结合《另类数据与复杂系统》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **要点自测。** 在《另类数据与复杂系统》的「代表性」知识点中，定义是什么？请同时写出它的作用机制。
7. **边界自测。** 《另类数据与复杂系统》对「代表性」的适用边界是怎样说明的？请举出文中一个例子或反例。
8. **要点自测。** 在《另类数据与复杂系统》的「选择偏差」知识点中，定义是什么？请同时写出它的作用机制。
9. **边界自测。** 《另类数据与复杂系统》对「选择偏差」的适用边界是怎样说明的？请举出文中一个例子或反例。
10. **要点自测。** 在《另类数据与复杂系统》的「隐私许可」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《另类数据与复杂系统》对「隐私许可」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** 随机样本有已知的入样概率，能计算设计标准误；非概率样本的入样概率未知，样本由平台、设备或行为选择产生，不能直接套用随机抽样公式，简单加权也未必能修复选择偏差。

**2.** 若未覆盖的 40% 出行更少，按 12 万/0.6 会高估；若更多，会低估。应先说明覆盖偏差，再用交通调查、公交刷卡或手机信令做外部校验，报告区间而不是单点。

**3.** 例如机场在航空网络中连接度很高，但这是地理位置与航线安排的结果，不是机场导致当地 GDP 增长；网络位置是结果或中介，不自动构成因果。

**4.** 参考答案：来源[1]为 National Institute of Standards and Technology 的《NIST Research Data Framework (RDaF), NIST SP 1500-18r2》（https://nvlpubs.nist.gov/nistpubs/SpecialPublications/1500-18/NIST.SP.1500-18r2.html，访问日期 2026-11-21），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：| RES-007 | 缺失异常与样本选择 | 先修 |。结合本文的核心内容：例子：例如用全国分层样本研究收入，需覆盖城乡、行业和年龄。 作答时还应写出边界或反例：例子：例如用全国分层样本研究收入，需覆盖城乡、行业和年龄。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：定义：代表性是样本在关键特征上反映总体，使样本结论可推广。 机制：代表性取决于抽样框、覆盖、响应和特征分布；加权和分层可改善，但不能修复缺失总体。

**7.** 参考答案：边界：代表性不是样本大；大样本若有覆盖偏差仍不代表性，网络样本和自愿响应会偏，特征选择也影响可比性。 例子：例如用全国分层样本研究收入，需覆盖城乡、行业和年龄。

**8.** 参考答案：定义：选择偏差是进入样本的机制与总体不同，导致估计偏离，如幸存者、自选择、非响应和覆盖不足。 机制：选择偏差来自样本定义、参与激励和数据可得性；可通过设计、加权、heckman 或边界分析缓解。

**9.** 参考答案：边界：选择偏差不是随机误差；它不会随样本增大消失，加权依赖正确模型，未观测选择难以修正，结论外推需谨慎。 例子：例如只调查主动回应者，或只用存活基金，样本系统性偏乐观。

**10.** 参考答案：定义：隐私许可是收集、使用和共享个人数据时尊重个人权利、知情同意和法律许可。 机制：隐私通过最小化、匿名化、聚合、访问控制和合规审查保护；许可涉及数据授权、二次使用和跨境传输。

**11.** 参考答案：边界：隐私不是删除姓名；准标识符可重识别，聚合也可能泄露，同意范围和二次使用常被忽略，合规不等于伦理充分。 例子：例如研究使用去标识化数据并取得同意，遵守个人信息保护法。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-027-01"></div>

<div data-photo="PH-RES-027-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] National Institute of Standards and Technology | NIST RDaF 给出研究数据全生命周期的框架，覆盖数据治理、质量、访问、共享、隐私、安全、保存与复用；不同阶段有不同角色与责任。本文用其支持数据许可、保存与复现记录。 |
| [2] International Monetary Fund | IMF 数据质量评估框架从完整性、方法、准确性、及时性、可获取性等维度评估数据；元数据应说明口径、来源与修订。本文用其支持数据质量与口径核验。 |
| [3] OECD Publishing, 2015 | 报告讨论大数据的经济潜力与风险，包括隐私侵犯与歧视、数据获取与共享壁垒、数据质量的多维性；把数据视为可复用的基础设施/非竞争性资本品，价值依赖上下文与复用；治理需平衡开放与隐私、知识产权。本文用其支持许可、隐私与数据治理。 |
| [4] NIST, 2020 | 隐私框架以 Identify-P、Govern-P、Control-P、Communicate-P、Protect-P 五功能管理数据处理带来的隐私风险；强调盘点数据流、访问控制、个人参与与保护措施；是自愿工具，不是法律。本文用其支持隐私风险与访问控制。 |
| [5] Cambridge University Press, 2016 | 该书覆盖图论、随机网络、无标度网络、度分布、网络鲁棒性、社区与传播；中心性/度等指标描述网络位置，但指标含义依赖网络定义与应用。本文用其支持网络结构、中心性与边定义。 |
| [6] European Journal for Philosophy of Science 3, 2013 | 论文把复杂系统概括为大量元素以无序方式互动、产生稳健组织与记忆；讨论反馈、非线性、涌现、多尺度与历史依赖；非线性并非所有复杂系统的必要条件，因果识别在反馈系统中更困难。本文用其支持复杂系统定义与线性外推限制。 |
| [7] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [8] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [9] World Bank | 世界银行世界发展指标（WDI）“Child employment in manufacturing, male (% of male economically active children ages 7-14)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“PASEC in Burkina Faso, CM1, French (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“PASEC in Cameroon, grades 2 and 5, Mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“National assessment for learning outcomes in Ethiopia, grade 10, Mathematics, optimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“TIMSS in Georgia, grade 4, Mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. National Institute of Standards and Technology. *NIST Research Data Framework (RDaF), NIST SP 1500-18r2*. National Institute of Standards and Technology. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/1500-18/NIST.SP.1500-18r2.html（访问日期：2026-10-30）
2. International Monetary Fund. *Fifth Review of the Fund's Data Standards Initiatives*. International Monetary Fund. https://www.imf.org/external/np/sta/dsbb/2003/eng/dqaf.htm（访问日期：2026-11-03）
3. OECD. *Data-Driven Innovation: Big Data for Growth and Well-Being*. OECD Publishing, 2015. https://www.oecd-ilibrary.org/content/dam/oecd/en/publications/reports/2015/10/data-driven-innovation_g1g503d8/9789264229358-en.pdf（访问日期：2026-11-21）
4. National Institute of Standards and Technology. *NIST Privacy Framework: A Tool for Improving Privacy through Enterprise Risk Management, Version 1.0*. NIST, 2020. https://www.nist.gov/privacy-framework（访问日期：2026-11-21）
5. Albert-László Barabási. *Network Science*. Cambridge University Press, 2016. https://networksciencebook.com/（访问日期：2026-11-21）
6. James Ladyman, James Lambert and Karoline Wiesner. *What is a Complex System?* European Journal for Philosophy of Science 3, 2013, pp. 33–67. https://doi.org/10.1007/s13194-012-0056-8（访问日期：2026-11-21）
8. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
9. World Bank. *Child employment in manufacturing, male (% of male economically active children ages 7-14) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SL.MNF.0714.MA.ZS>（访问日期：2026-12-19）
10. World Bank. *PASEC in Burkina Faso, CM1, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_BFA.PASEC.CM1.FR>（访问日期：2026-12-19）
11. World Bank. *PASEC in Cameroon, grades 2 and 5, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_CMR.PASEC.25.MAT>（访问日期：2026-12-19）
12. World Bank. *National assessment for learning outcomes in Ethiopia, grade 10, Mathematics, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_ETH.LEAR.TEST.10.MAT.OPT>（访问日期：2026-12-19）
13. World Bank. *TIMSS in Georgia, grade 4, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_GEO.TIMSS.4.MAT.MEAN>（访问日期：2026-12-19）
