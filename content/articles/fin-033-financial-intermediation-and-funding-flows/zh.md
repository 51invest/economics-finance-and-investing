---
lang: zh-CN
title: 金融中介与直接融资：储蓄如何变成投资
slug: financial-intermediation-and-funding-flows
summary: >-
  金融不是“钱生钱”，而是把分散的储蓄、风险和期限重新排列，送到需要资金的项目手里。直接融资让资金使用者面对投资者，间接融资让银行等中介先吸收存款再发放贷款；两条路的成本、信息和风险承担完全不同。
---


## 定义

**金融中介**（financial intermediation）是把资金盈余部门的储蓄，转换成资金短缺部门可使用的资金的过程。家庭、企业和政府都可能同时是盈余部门和短缺部门；金融系统把期限、金额、信用和风险重新打包，让“我现在不用钱”和“我现在要用钱”能够匹配[1]。**直接融资**是资金使用者直接向投资者发行股票、债券或基金份额；**间接融资**是银行、保险、基金等中介先向储蓄者取得资金，再向使用者投放。

本文不讨论“哪种融资方式更高级”，而是把两条路放在同一张流量表上：谁提供资金、谁承担信用风险、谁获得价差，以及中介在什么条件下比直接交易更便宜。

## 直觉

把金融系统想成一套水管：储蓄是分散在千家万户的水，投资是需要稳定水压的工厂。直接融资像让工厂自己挨家挨户接水管，省掉中间泵站，但工厂要自己判断每户的水量和水质；间接融资像先由泵站集中收水，再按工厂的管径输送，泵站要承担漏水和错配的成本。

中介存在的理由不是“多收一道钱”，而是它能做三件直接交易很难做的事：把小额储蓄聚成大额资金，把短期存款转换成长期贷款，用专业审查降低信息不对称。它收取的价差，本质上是对这三件事的收费，也是对承担风险的补偿[2]。

## 正式表达

设资金盈余部门的储蓄为 \(S\)，资金短缺部门的投资为 \(I\)，中介的运营与信用成本为 \(c\)，存款利率为 \(r_D\)，贷款利率为 \(r_L\)。中介的净价差可以写成：

$$
s = r_L - r_D - c
$$

其中 \(c\) 包括获客、系统、人工、坏账和资本占用。若把信用损失单独写出，则：

$$
s = r_L - r_D - c_{op} - p\,L
$$

\(c_{op}\) 是运营成本，\(p\) 是违约概率，\(L\) 是违约损失率。价差不是“利润”的同义词；它先要覆盖成本，剩下的才是资本回报。

| 符号 | 含义 | 本文口径 |
|---|---|---|
| \(S\) | 储蓄流量 | 资金盈余部门可贷出的资金 |
| \(I\) | 投资流量 | 资金短缺部门的资金使用 |
| \(r_L-r_D\) | 毛价差 | 未扣运营与信用成本 |
| \(c\) | 中介成本 | 运营、获客、资本与坏账 |

## 适用条件

- 储蓄者和使用者对期限、金额和风险的需求不能直接匹配时，中介的转换功能才有价值。
- 中介必须能持续获得低成本、相对稳定的资金来源，否则期限错配会变成流动性风险。
- 信息不对称程度越高，专业审查和贷后监督越重要；但审查不能消除全部风险，只能改变风险的分担。
- 直接融资适合信息透明、投资者能自行定价的标准化资产；复杂或关系型资产往往仍要中介参与。
- 监管资本、存款保险和最后贷款人安排会改变中介的成本，不能只看账面利差。

## 例子与计算

假设某银行吸收 100 单位存款，存款利率 2.0%；发放 100 单位贷款，贷款利率 6.0%；运营成本 1.0 单位，预期信用损失 0.8 单位。毛价差为 \(6.0\%-2.0\%=4.0\%\)，扣掉运营和信用损失后，净价差为 \(4.0\%-1.0\%-0.8\%=2.2\%\)。

| 项目 | 数值 | 说明 |
|---|---|---|
| 存款利率 | 2.0% | 储蓄者获得的资金价格 |
| 贷款利率 | 6.0% | 借款人支付的价格 |
| 运营与信用成本 | 1.8% | 1.0% 运营 + 0.8% 预期损失 |
| 净价差 | 2.2% | 覆盖成本后的剩余 |

如果违约概率从 2% 升到 5%，违约损失率仍为 40%，预期信用损失从 0.8% 升到 2.0%，净价差降到 1.0%。这说明同样的贷款利率下，风险上升会先吃掉中介的缓冲，而不是自动转嫁给储户。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-fin-033-1-title fig-fin-033-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-033-1-title">储蓄到投资的金融中介传导链</title>
    <desc id="fig-fin-033-1-desc">家庭储蓄 30 30，中介转换 28 28，企业投资 28 28。毛利差 4.0% 扣除运营 1.0% 与信用损失 0.8%，净价差 2.2%。若损失升到 2.0%，净价差只剩 1.0%。单位：百分比与资金单位，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">S=30；I=28；净价差 s=rL-rD-c</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">家庭储蓄 30</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">30</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">分散、短期</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">追求安全</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">中介转换 28</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">28</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">聚合、期限转换</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">审查与定价</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">企业投资 28</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">28</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">长期、集中</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">承担项目风险</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">价差先覆盖成本，再谈资本回报</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">毛利差 4.0% 扣除运营 1.0% 与信用损失 0.8%，净价差 2.2%</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">若损失升到 2.0%，净价差只剩 1.0%</text>
  </svg>
  <figcaption>图 1：家庭储蓄 30，中介转换 28，企业投资 28。毛利差 4.0% 扣除运营 1.0% 与信用损失 0.8%，净价差 2.2%。若损失升到 2.0%，净价差只剩 1.0%。单位：百分比与资金单位，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-033-2-title fig-fin-033-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-033-2-title">存贷价差算例：100 单位资金</title>
    <desc id="fig-fin-033-2-desc">存贷价差算例：100 单位资金。储户一侧：存入资金 100，存款利率 2.0%，储户收益 2.0；借款人一侧：Loan 100，Loan rate 6.0%，Borrower cost 6.0。运营成本 1.0、预期信用损失 0.8；净价差 2.2，等于 4.0 毛利差扣 1.8 成本。单位：资金单位与百分比，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">净价差 = 6.0%-2.0%-1.0%-0.8% = 2.2%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">储户一侧</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">存入资金</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">100</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">存款利率</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2.0%</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">储户收益</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2.0</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">借款人一侧</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">贷出资金</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">100</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">贷款利率</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6.0%</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">借款人成本</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6.0</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">运营成本 1.0、预期信用损失 0.8；净价差 2.2，等于 4.0 毛利差扣 1.8 成本</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：资金单位与百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 2：存贷价差算例：100 单位资金。储户一侧：存入资金 100，存款利率 2.0%，储户收益 2.0；借款人一侧：Loan 100，Loan rate 6.0%，Borrower cost 6.0。运营成本 1.0、预期信用损失 0.8；净价差 2.2，等于 4.0 毛利差扣 1.8 成本。单位：资金单位与百分比，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-033-3-title fig-fin-033-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-033-3-title">直接融资与间接融资的分工对比</title>
    <desc id="fig-fin-033-3-desc">直接融资与间接融资的分工对比。直接融资：资金来源 投资者，风险承担 投资者，关键成本 披露与承销；间接融资：资金来源 存款人，风险承担 中介资本，关键成本 审查与资本。两条路都可能便宜，取决于信息透明度、资产标准化程度和风险由谁定价。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">直接融资</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">资金来源</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">投资者</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">风险承担</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">投资者</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">关键成本</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">披露与承销</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">间接融资</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">资金来源</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">存款人</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">风险承担</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">中介资本</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">关键成本</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">审查与资本</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">两条路都可能便宜，取决于信息透明度、资产标准化程度和风险由谁定价</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：直接融资与间接融资的分工对比。直接融资：资金来源 投资者，风险承担 投资者，关键成本 披露与承销；间接融资：资金来源 存款人，风险承担 中介资本，关键成本 审查与资本。两条路都可能便宜，取决于信息透明度、资产标准化程度和风险由谁定价。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-033-4-title fig-fin-033-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-033-4-title">金融中介发挥作用的6 个条件</title>
    <desc id="fig-fin-033-4-desc">金融中介发挥作用的6 个条件。期限不能直接匹配；金额不能直接匹配；信息不对称较高；风险需要分散；资金来源相对稳定；监管与资本可承受。6 项中任何一项不成立，直接交易或非中介结构都可能更合适；是否采用中介不是意识形态选择。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对这6 项，再判断是否需要中介</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">期限不能直接匹配</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">短存长贷需要转换</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">金额不能直接匹配</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">小额储蓄聚成大额</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">信息不对称较高</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">审查与贷后监督有价</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">风险需要分散</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">组合降低单一暴露</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">资金来源相对稳定</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">否则错配变成挤兑</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">监管与资本可承受</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">资本、保险与准入</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项中任何一项不成立，直接交易或非中介结构都可能更合适；是否采用中介不是意识形态选择</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：金融中介发挥作用的6 个条件。期限不能直接匹配；金额不能直接匹配；信息不对称较高；风险需要分散；资金来源相对稳定；监管与资本可承受。6 项中任何一项不成立，直接交易或非中介结构都可能更合适；是否采用中介不是意识形态选择。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-033-turnover-ratio-5-zh-t wbf-fin-033-turnover-ratio-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-033-turnover-ratio-5-zh-t">股票换手率：五国（2003—2024）</title>
<desc id="wbf-fin-033-turnover-ratio-5-zh-d">世界银行国内股票换手率（成交额占平均市值比重），2003—2024 年五国完整年度序列，共 22 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,199.4 60.1,185.8 78.2,191.6 96.3,190.4 114.4,176.4 132.5,148.6 150.6,148.8 168.7,153.7 186.8,157.1 204.9,178.1 223.0,157.3 241.0,155.8 259.1,56.7 277.2,137.9 295.3,156.3 313.4,153.2 331.5,150.9 349.6,135.3 367.7,127.5 385.8,126.2 403.9,129.9 422.0,121.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,186.4 60.1,184.8 78.2,172.5 96.3,170.9 114.4,150.2 132.5,82.3 150.6,145.8 168.7,152.5 186.8,133.5 204.9,164.9 223.0,177.3 241.0,173.8 259.1,167.8 277.2,192.6 295.3,185.1 313.4,169.2 331.5,188.4 349.6,191.2 367.7,192.7 385.8,187.3 403.9,199.2 422.0,201.9"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,198.2 60.1,191.8 78.2,192.6 96.3,184.0 114.4,172.4 132.5,155.8 150.6,184.8 168.7,186.7 186.8,180.3 204.9,192.1 223.0,178.8 241.0,187.0 259.1,185.9 277.2,188.9 295.3,193.3 313.4,184.1 331.5,197.0 349.6,192.8 367.7,191.9 385.8,187.6 403.9,189.5 422.0,184.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,192.8 60.1,191.2 78.2,188.3 96.3,184.0 114.4,171.5 132.5,93.0 150.6,177.3 168.7,189.2 186.8,179.2 204.9,196.4 223.0,202.1 241.0,200.3 259.1,196.4 277.2,199.6 295.3,203.6 313.4,193.3 331.5,203.1 349.6,197.7 367.7,204.5 385.8,201.9 403.9,209.2 422.0,210.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,193.8 60.1,194.0 78.2,199.3 96.3,200.9 114.4,206.4 132.5,179.8 150.6,198.9 168.7,204.8 186.8,205.1 204.9,209.9 223.0,210.1 241.0,210.1 259.1,209.8 277.2,209.7 295.3,209.4 313.4,215.3 331.5,206.4 349.6,200.6 367.7,203.2 385.8,208.5 403.9,210.2 422.0,203.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">516.3 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-5.6 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2003</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：股票换手率：五国（2003—2024）。单位：%；样本：2003—2024 年5国完整年度序列，共 22 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（CM.MKT.TRNR），见来源[12]；可复算数据表：docs/data-verification/wb-fin-033-turnover-ratio.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-033-bank-credit-private-6-zh-t wbf-fin-033-bank-credit-private-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-033-bank-credit-private-6-zh-t">银行对私营部门国内信贷占 GDP 比重：五国（2001—2023）</title>
<desc id="wbf-fin-033-bank-credit-private-6-zh-d">世界银行银行对私营部门国内信贷占 GDP 比重年度序列，2001—2023 年五国完整年度数据，共 23 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,136.5 59.3,129.4 76.5,121.6 93.8,128.4 111.1,134.9 128.4,137.5 145.6,140.9 162.9,144.6 180.2,123.0 197.5,120.9 214.7,124.1 232.0,118.6 249.3,113.5 266.5,107.9 283.8,96.1 301.1,92.6 318.4,93.7 335.6,90.8 352.9,83.7 370.2,67.0 387.5,72.5 404.7,64.4 422.0,56.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,194.1 59.3,193.9 76.5,192.8 93.8,191.0 111.1,189.1 128.4,187.2 145.6,185.0 162.9,184.8 180.2,190.4 197.5,192.0 214.7,193.6 232.0,194.3 249.3,195.2 266.5,194.7 283.8,193.4 301.1,192.3 318.4,192.2 335.6,192.5 352.9,192.1 370.2,190.6 387.5,194.1 404.7,193.2 422.0,195.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,140.9 59.3,147.7 76.5,151.3 93.8,153.9 111.1,150.6 128.4,149.7 145.6,149.6 162.9,149.3 180.2,144.3 197.5,147.6 214.7,146.8 232.0,146.2 249.3,143.5 266.5,143.8 283.8,145.4 301.1,143.6 318.4,141.6 335.6,141.3 352.9,137.6 370.2,127.8 387.5,129.5 404.7,128.8 422.0,130.0"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,133.9 59.3,135.0 76.5,136.6 93.8,140.0 111.1,141.3 128.4,144.6 145.6,149.4 162.9,149.5 180.2,148.1 197.5,158.0 214.7,161.5 232.0,162.6 249.3,164.1 266.5,167.0 283.8,168.2 301.1,169.0 318.4,169.3 335.6,168.8 352.9,167.6 370.2,162.4 387.5,163.7 404.7,164.9 422.0,168.9"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 59.3,211.7 76.5,212.3 93.8,207.8 111.1,204.0 128.4,200.5 145.6,198.6 162.9,194.7 180.2,196.1 197.5,193.7 214.7,193.0 232.0,192.4 249.3,191.9 266.5,192.4 283.8,192.4 301.1,205.9 318.4,205.9 335.6,205.2 352.9,205.3 370.2,203.3 387.5,207.2 404.7,206.0 422.0,203.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">202.5 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">15.7 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2001</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：银行对私营部门国内信贷占 GDP 比重：五国（2001—2023）。单位：% GDP；样本：2001—2023 年5国完整年度序列，共 23 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（FD.AST.PRVT.GD.ZS），见来源[13]；可复算数据表：docs/data-verification/wb-fin-033-bank-credit-private.csv。</figcaption>
</figure>

## 常见误解

**“中介只是多了一道收费。”** 中介收费对应的是聚合、期限转换和风险审查；如果这些功能由平台或基金完成，成本只是换了名字，不会消失[2]。

**“直接融资一定更便宜。”** 直接融资省掉银行价差，但发行人自己要承担承销、评级、投资者关系和信息披露成本；信息越不透明，这些成本越高[3]。

**“存款没有风险。”** 存款保险和监管降低了挤兑风险，但真实购买力仍受利率、通胀和机构稳健性影响；安全的是名义求偿权，不是购买力。

### 决策单：金融功能与资金盈余短缺、直接融资与间接融资、中介价差、信息与风险承担 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《金融中介与直接融资：储蓄如何变成投资》时先问：现金流发生在哪一天，谁承担哪一段风险，“金融功能与资金盈余短缺”和“直接融资与间接融资”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写金融功能与资金盈余短缺：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？““中介只是多了一道收费。””往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写直接融资与间接融资与中介价差、信息与风险承担的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-033｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-033｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-033｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-033｜如果只能保留一行，就保留中介价差、信息与风险承担的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-033｜这张单子不是一次性作业。每读到一个新数字，就回到“金融功能与资金盈余短缺”或“中介价差、信息与风险承担”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-033｜存档时把《金融中介与直接融资：储蓄如何变成投资》的“金融功能与资金盈余短缺”与“中介价差、信息与风险承担”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-033｜来源怎么用：完整出处见文末来源。这条来自Julie Dahlquist; Rainford Knight，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 关联

- 与 **FIN-025 金融导论** 的关系：母文给出模块总框架；本文把「储蓄如何经过中介变成投资，以及价差由谁承担」单独拆开，落到可计算的例子和适用条件上。
- 与 **FIN-012 利率种类与口径** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「储蓄如何经过中介变成投资，以及价差由谁承担」。
- 与 **FIN-027 保险与养老制度** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「储蓄如何经过中介变成投资，以及价差由谁承担」。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 流量题：某经济体中家庭储蓄 30、企业投资 28，其他条件不变。用本文口径说明 2 的资金缺口由谁提供，并指出这 2 是否等于“中介利润”。
2. 价差题：存款利率 1.5%、贷款利率 5.5%、运营成本 0.9%、预期信用损失 0.6%。净价差是多少？若信用损失翻倍，净价差变成多少？
3. 条件题：一家信息不透明的小企业想绕过银行直接发债。请列出三项会显著抬高其直接融资成本的因素，并说明中介在哪些环节仍不可替代。
4. 用 100 字说明“金融中介与直接融资：储蓄如何变成投资”里的核心指标，必须写出分母和单位。
5. 把“金融功能与资金盈余短缺”与“直接融资与间接融资”各写成一个可观察变量，并指出二者的时间差。
6. 给“中介价差、信息与风险承担”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《金融中介与直接融资：储蓄如何变成投资》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《金融中介与直接融资：储蓄如何变成投资》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《金融中介与直接融资：储蓄如何变成投资》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **回源核对。** 回到来源[1]《Principles of Finance 2e, 1 Why It Matters》，找出正文关于“金融功能与资金盈余短缺”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《金融中介与直接融资：储蓄如何变成投资》中哪一个结论需要重写。
11. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“金融功能与资金盈余短缺”。
12. **来源复核（高阶）。** 在《金融中介与直接融资：储蓄如何变成投资》中，核心来源[1]《Principles of Finance 2e, 1 Why It Matters》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 FIN-025 金融导论 的关系：母文给出模块总框架；本文把「储蓄如何经过中介变成投资，以及价差由谁承担」单独拆开，落到可计算的例子和适用条件上。请结合《金融中介与直接融资：储蓄如何变成投资》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 1 Why It Matters》（https://openstax.org/books/principles-finance-2e/pages/1-why-it-matters，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 FIN-025 金融导论 的关系：母文给出模块总框架；本文把「储蓄如何经过中介变成投资，以及价差由谁承担」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：金融中介（financial intermediation）是把资金盈余部门的储蓄，转换成资金短缺部门可使用的资金的过程。 作答时还应写出边界或反例：储蓄者和使用者对期限、金额和风险的需求不能直接匹配时，中介的转换功能才有价值。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-033-01"></div>

<div data-photo="PH-FIN-033-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 用于核对本文关于「金融中介与资金流量」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] OpenStax | 用于核对本文关于「金融中介与资金流量」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] OpenStax | 用于核对本文关于「金融中介与资金流量」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] BIS | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“B-READY: Financial Services Pillar 2: Accessibility of Information in Credit Infrastructure”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Number of parallel implementation units, education sector”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Portfolio Investment, net (BoP, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Net bilateral aid flows from DAC donors, Switzerland (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Net bilateral aid flows from DAC donors, Czechia (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国股票市场交易活跃度与直接融资参与度；换手率高可能来自投机与高频交易，不等于融资效率或投资者回报更高。 |
| [13] 世界银行 | 用于展示五国银行对私营部门国内信贷占 GDP 比重，作为金融中介规模的背景；不等于直接融资比重或储蓄转化效率。 |

## 来源

1. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 1 Why It Matters*, OpenStax. https://openstax.org/books/principles-finance-2e/pages/1-why-it-matters
2. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 1.5 Markets and Participants*, OpenStax. https://openstax.org/books/principles-finance-2e/pages/1-5-markets-and-participants
3. Lawrence J. Gitman; Carl McDaniel; Amit Shah; Monique Reece; Linda K. B. Pankratz, *Introduction to Business, 15.3 U.S. Financial Institutions*, OpenStax. https://openstax.org/books/introduction-business/pages/15-3-u-s-financial-institutions
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-11-25）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *B-READY: Financial Services Pillar 2: Accessibility of Information in Credit Infrastructure — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.FS.P2>（访问日期：2026-12-19）
8. World Bank. *Number of parallel implementation units, education sector — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.5_PIU>（访问日期：2026-12-19）
9. World Bank. *Portfolio Investment, net (BoP, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BN.KLT.PTXL.CD>（访问日期：2026-12-19）
10. World Bank. *Net bilateral aid flows from DAC donors, Switzerland (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.CHEL.CD>（访问日期：2026-12-19）
11. World Bank. *Net bilateral aid flows from DAC donors, Czechia (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.CZEL.CD>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator CM.MKT.TRNR: Stocks traded, turnover ratio of domestic shares (%)*. World Bank. <https://data.worldbank.org/indicator/CM.MKT.TRNR>（访问日期：2026-12-21）
13. World Bank. *World Bank Open Data indicator FD.AST.PRVT.GD.ZS: Domestic credit to private sector by banks (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/FD.AST.PRVT.GD.ZS>（访问日期：2026-12-21）
