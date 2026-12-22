---
lang: zh-CN
title: 绩效归因：收益从哪里来
slug: performance-attribution-allocation-selection
summary: >-
  绩效归因把组合与基准的差异拆成配置、选择和交互三部分：选对行业、选对个股、以及两者叠加的效果。没有归因，业绩好坏只能靠故事；有了归因，才能判断下一次是否可复制。
---


## 问题

组合跑赢基准 2.5 个百分点，是因为超配了强势行业，还是因为选了个股，还是两者叠加？绩效归因要把这个总差异拆开，否则“经理很厉害”只是无法证伪的故事。归因也用于解释跑输：是配置错了，还是选股拖累[1]。

## 输入

需要组合与基准的行业权重、个股权重、各行业与个股收益、现金与费用、期间长度。若用因子归因，还需要因子收益与暴露。数据必须同口径：行业分类、收益计算（时间加权或资金加权）和费用处理要一致[2]。

## 假设

第一，基准可代表组合的正常暴露；第二，行业与个股收益可加总；第三，权重在期间内不频繁变动，或已按日/月重构；第四，费用与现金拖累单独列出；第五，残差不是能力，而是模型未解释部分[3]。

## 步骤

第一步，算总超额：\(R_p - R_b\)。第二步，算配置效应：\((w_p - w_b) \times R_b\)，逐行业加总。第三步，算选择效应：\(w_b \times (R_{p,i} - R_{b,i})\)。第四步，算交互效应：\((w_p - w_b) \times (R_{p,i} - R_{b,i})\)。第 5 步，加总并核对残差。第六步，把费用、现金和汇率单独列示。

## 结果解读

假设总超额 2.5%，配置贡献 1.2%、选择贡献 0.9%、交互贡献 0.4%。说明经理既超配了强势行业，也在行业内选出了更好的个股。若配置贡献为负、选择为正，则是“选股强但行业押错”。归因不是预测工具，而是解释工具。

## 失败条件

第一，基准与组合风格差异过大；第二，行业分类变化；第三，权重频繁变动未重构；第四，费用与现金未剥离；第五，样本期太短；第六，残差被当成 alpha。出现这些条件，归因结果可能误导。

## 复现

用同一套权重与收益数据重算三项效应，检查加总是否等于总超额；换一个基准和行业分类做稳健性；把费用、现金和汇率逐项对账。复现记录要包括数据版本与计算频率。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-033-1-title fig-inv-033-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-033-1-title">超额收益的三项拆解</title>
    <desc id="fig-inv-033-1-desc">配置 1.2% 1.2%，选择 0.9% 0.9%，交互 0.4% 0.4%。1.2+0.9+0.4=2.5 个百分点；残差要单独核对。单位：百分比，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Rp-Rb=A+S+I</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">配置 1.2%</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1.2%</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">行业权重</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">基准</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">选择 0.9%</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">0.9%</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">个股</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">行业内</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">交互 0.4%</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">0.4%</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">权重×选股</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">总超额不是单一能力，而是三层叠加</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">1.2+0.9+0.4=2.5 个百分点；残差要单独核对</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 1：配置 1.2%，选择 0.9%，交互 0.4%。1.2+0.9+0.4=2.5 个百分点；残差要单独核对。单位：百分比，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-033-2-title fig-inv-033-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-033-2-title">Brinson 归因算例</title>
    <desc id="fig-inv-033-2-desc">Brinson 归因算例。组合：行业权重 60%，行业收益 10%，总收益 8.5%；基准：Sector weight 50%，Sector return 8%，Total 6%。超配强势行业并获得行业内选股收益，合计超额 2.5%。单位：百分比，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">2.5%=1.2%+0.9%+0.4%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">组合</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">行业权重</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">60%</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">行业收益</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">10%</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">总收益</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">8.5%</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">基准</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">行业权重</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">50%</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">行业收益</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">8%</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">总收益</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">超配强势行业并获得行业内选股收益，合计超额 2.5%</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 2：Brinson 归因算例。组合：行业权重 60%，行业收益 10%，总收益 8.5%；基准：Sector weight 50%，Sector return 8%，Total 6%。超配强势行业并获得行业内选股收益，合计超额 2.5%。单位：百分比，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-033-3-title fig-inv-033-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-033-3-title">Brinson 与因子归因的对比</title>
    <desc id="fig-inv-033-3-desc">Brinson 与因子归因的对比。Brinson：维度 行业/个股，输出 配置/选择，适用 主动股票；因子归因：维度 因子暴露，输出 beta/alpha，适用 多资产/量化。Brinson 更贴近行业与个股决策，因子归因更贴近风险暴露；两者可以互相校验。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Brinson</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">维度</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">行业/个股</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">输出</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">配置/选择</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">适用</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">主动股票</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">因子归因</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">维度</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">因子暴露</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">输出</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">beta/alpha</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">适用</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">多资产/量化</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Brinson 更贴近行业与个股决策，因子归因更贴近风险暴露；两者可以互相校验</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：Brinson 与因子归因的对比。Brinson：维度 行业/个股，输出 配置/选择，适用 主动股票；因子归因：维度 因子暴露，输出 beta/alpha，适用 多资产/量化。Brinson 更贴近行业与个股决策，因子归因更贴近风险暴露；两者可以互相校验。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-033-4-title fig-inv-033-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-033-4-title">绩效归因适用的 6 个条件</title>
    <desc id="fig-inv-033-4-desc">绩效归因适用的 6 个条件。基准合理；分类稳定；权重重构；费用剥离；样本足够；残差解释。6 项缺一，归因可能把残差误当能力；是否可信取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对基准、分类、权重与费用</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">基准合理</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">风格匹配</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">分类稳定</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">行业定义</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">权重重构</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">日/月频率</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">费用剥离</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">管理+交易</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">样本足够</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">跨周期</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">残差解释</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">不是 alpha</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项缺一，归因可能把残差误当能力；是否可信取决于这些条件</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：绩效归因适用的 6 个条件。基准合理；分类稳定；权重重构；费用剥离；样本足够；残差解释。6 项缺一，归因可能把残差误当能力；是否可信取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

## 深化：多期链接、交互项与归因的边界

单期归因可以加总，但多期归因不能简单把每期效应相加。若第一期组合涨 20%、第二期跌 10%，算术相加是 10%，几何收益是 `1.2×0.9−1=8%`；配置、选择和交互效应也会因复利基数变化而失真。多期归因要用**几何链接**或**平滑算法**，把每期效应按组合和基准的复利路径重新加权。

**交互项不是残差。** 配置效应回答“超配了哪个行业”，选择效应回答“在行业内选得好不好”，交互效应回答“超配的行业恰好也是选股强的行业”。交互项可正可负：超配强势行业且在该行业选股强，交互为正；超配强势行业但选股弱，交互为负。把交互项全部归入“选股能力”，会高估经理；全部归入“配置运气”，会低估经理。

**Brinson 归因有三种口径**：BHB 把交互项单列；Brinson-Fachler 用基准行业收益与总基准收益之差调整配置项；Brinson 1986 把交互并入选择。口径不同，配置与选择的数字会变化；报告必须写明用哪一种，不能跨口径比较。

**归因不能证明因果。** 它解释“收益来自哪里”，不能证明“经理有意为之”。若经理事后说“我早就看好这个行业”，归因无法验证；要结合持仓变化、交易记录和事前备忘录。

**边界**：归因依赖基准和分类。基准选错、行业分类变化、权重未重构，都会制造假配置或假选择；归因结果要配合风险模型、费用分析和定性复盘，而不是单独作为考核依据[1][2][3]。

**归因频率与考核周期要匹配。** 日频归因受单日波动影响大，适合交易复盘；月频、季频适合考核，但样本少、显著性弱。若用 12 个季度判断经理能力，配置和选择效应的标准误可能大到无法区分“能力”与“运气”。报告应给出归因频率、样本长度和置信区间。

**基准的选择决定结论。** 用宽基指数、风格指数还是同类基金平均，配置效应和选择效应会不同。若基准包含组合不能投资的资产（如小盘股、海外市场），归因会制造“配置能力”的假象。基准应与组合的投资范围、风格和风险暴露匹配，并在事前确定，不能事后挑选。

**归因要落到可行动的结论。** 若配置贡献主要来自超配某个行业，要问这个超配是研究结论还是偶然漂移；若选择贡献为负，要问是选股逻辑失效还是交易成本拖累。归因报告的价值在于提出下一个问题，不是给经理打分[2][3]。

**归因不是唯一证据。** 它要与持仓记录、交易日志、风险暴露和事前研究互相印证；单靠一张归因表，无法区分能力、风格和运气。同一经理的归因应连续多期比较，单期结论不足以判断稳定能力。

### 决策单：配置、选择与交互、Brinson 与因子归因、基准、费用与残差 怎么放进同一张表

这张组合单先写约束，不写观点。读《绩效归因：收益从哪里来》时先问：组合的负债、期限、税基和可交易范围是什么？“配置、选择与交互”和“Brinson 与因子归因”在哪个账户、哪一段期限里比较？这是方法文，先把输入、步骤和失败条件写全。

先写配置、选择与交互的口径：总收益还是价格收益、税前还是税后、本币还是外币？“把相关关系当成因果关系”多半是把不同账户、不同期限的收益放在一张表上；先统一币种、费用和再平衡频率，再谈优劣。

接着写Brinson 与因子归因与基准、费用与残差的关系：风险预算、相关性、流动性和交易成本各改变多少，最后落到组合的哪一项？若某一环只是假设，就在表里标出来，不要把它写成已实现的事实。

INV-033｜然后把正文组合算例放回同一张表：先抄下币种、费用、再平衡频率和原始数值，按同一口径复算一次，再改一个参数看结果是否翻转。若结果只在某个假设下成立，就把这个假设写在表头；换了假设就翻转的结论，只能作为情景，不能作为配置依据。

INV-033｜最后写反证：若相关性上升、流动性变差、税后收益被费用吃掉，配置、选择与交互的优势是否还在？把翻转条件写进组合单，才知道什么时候应该减仓、换仓或什么都不做。

INV-033｜再把负债和期限放进来。长期负债配短久期资产、浮动负债配固定收益，都会让“平均收益”在某个时点失效；组合单要写现金流到期表，不能只写预期收益和波动率。

INV-033｜如果只能保留一行，就保留基准、费用与残差的再平衡规则：什么信号触发、多久检查一次、交易成本上限是多少。其余解释可以压缩，这一行不能省；它决定这套配置能不能被持续执行。

INV-033｜这张单子不是一次性作业。每读到一个新数字，就回到“配置、选择与交互”或“基准、费用与残差”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

INV-033｜存档时把《绩效归因：收益从哪里来》的“配置、选择与交互”与“基准、费用与残差”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

INV-033｜来源怎么用：完整出处见文末来源。这条来自CFA Institute，只支撑方法或口径，不构成投资建议。引用时把作者、标题、年份和访问日期写全，别把历史示例当成未来收益。

## 关联

- 与 **INV-021 绩效评价与归因** 的关系：母文给出模块总框架；本文把「配置、选择与交互如何拆开，以及残差意味着什么」单独拆开，落到可计算的例子和适用条件上。
- 与 **INV-031 策略的收益来源：beta、因子与容量** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「配置、选择与交互如何拆开，以及残差意味着什么」。
- 与 **INV-025 投资策略** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「配置、选择与交互如何拆开，以及残差意味着什么」。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 归因题：总超额 2.5%、配置 1.2%、选择 0.9%。交互效应是多少？
2. 解释题：配置为负、选择为正，说明经理的能力在哪一层？请写一句。
3. 条件题：列出绩效归因失效的三项条件，并说明每项如何影响结论。
4. 多期题：第一期涨 20%、第二期跌 10%，算术相加与几何收益各是多少？为什么不能直接加总归因效应？
5. 交互题：超配强势行业且在该行业选股强，交互项为正还是负？若选股弱呢？
6. 用 100 字说明“绩效归因：收益从哪里来”里的核心指标，必须写出分母和单位。
7. 把“配置、选择与交互”与“Brinson 与因子归因”各写成一个可观察变量，并指出二者的时间差。
8. 给“基准、费用与残差”找一个规则变化，说明它如何改变样本覆盖。
9. 结合《绩效归因：收益从哪里来》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
10. 结合《绩效归因：收益从哪里来》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
11. 结合《绩效归因：收益从哪里来》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
12. **证据分级。** 从《绩效归因：收益从哪里来》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
13. **概念迁移。** 把《绩效归因：收益从哪里来》中“配置、选择与交互”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
14. **来源复核（高阶）。** 在《绩效归因：收益从哪里来》中，核心来源[1]《Global Investment Performance Standards (GIPS)》（CFA Institute）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
15. **跨文综合（高阶）。** 本文「关联」指出：与 INV-021 绩效评价与归因 的关系：母文给出模块总框架；本文把「配置、选择与交互如何拆开，以及残差意味着什么」单独拆开，落到可计算的例子和适用条件上。请结合《绩效归因：收益从哪里来》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**14.** 参考答案：来源[1]为 CFA Institute 的《Global Investment Performance Standards (GIPS)》（https://rpc.cfainstitute.org/gips-standards，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**15.** 参考答案：与 INV-021 绩效评价与归因 的关系：母文给出模块总框架；本文把「配置、选择与交互如何拆开，以及残差意味着什么」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：绩效归因把组合与基准的差异拆成配置、选择和交互三部分：选对行业、选对个股、以及两者叠加的效果。 作答时还应写出边界或反例：绩效归因把组合与基准的差异拆成配置、选择和交互三部分：选对行业、选对个股、以及两者叠加的效果。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-033-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] CFA Institute | 用于核对本文关于「绩效归因」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] OpenStax, Rice University | 用于核对本文关于「绩效归因」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] OpenStax, Rice University | 用于核对本文关于「绩效归因」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] FINRA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Urban population living in areas where elevation is below 5 meters (% of total population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Population living in areas where elevation is below 5 meters (% of total population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Firms where largest owner is also the top manager (% of firms)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, UNICEF to Kyrgyzstan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. CFA Institute, *Global Investment Performance Standards (GIPS)*, CFA Institute. https://rpc.cfainstitute.org/gips-standards
2. Julie Dahlquist; Rainford Knight, *Principles of Finance, 15.2 Risk and Return to Multiple Assets*, OpenStax, Rice University. https://openstax.org/books/principles-finance/pages/15-2-risk-and-return-to-multiple-assets
3. Julie Dahlquist; Rainford Knight, *Principles of Finance, 15.4 Applications in Performance Measurement*, OpenStax, Rice University. https://openstax.org/books/principles-finance/pages/15-4-applications-in-performance-measurement
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. World Bank. *Urban population living in areas where elevation is below 5 meters (% of total population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.POP.EL5M.UR.ZS>（访问日期：2026-12-19）
8. World Bank. *Population living in areas where elevation is below 5 meters (% of total population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.POP.EL5M.ZS>（访问日期：2026-12-19）
9. World Bank. *Firms where largest owner is also the top manager (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.LOTM.ZS>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, UNICEF to Kyrgyzstan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.3_KGZ.TOTA.AID.ADPP.UNICEF>（访问日期：2026-12-19）
