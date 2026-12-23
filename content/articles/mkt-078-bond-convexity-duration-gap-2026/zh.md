---
lang: zh-CN
title: "债券凸性与久期缺口：价格—收益率非线性、免疫与局限"
slug: bond-convexity-duration-gap-2026
summary: "解释修正久期与凸性的近似关系、凸性对大幅利率变动的价值，以及组合免疫的假设与失效条件。"
---

## 定义

债券价格与到期收益率呈反向关系，但并非直线：收益率下降带来的价格上涨，通常大于同等幅度收益率上升带来的价格下跌。修正久期衡量价格对收益率的一阶敏感度，凸性衡量曲率，即价格—收益率曲线弯曲的程度 [1][2]。

固定票息、不含期权的普通债券具有正凸性；含赎回权或回售权的债券在行权附近可能出现负凸性。组合免疫试图让资产与负债的久期和凸性匹配，使利率变化对净值的影响在小幅变动时近似抵消；但免疫需要再投资收益率、现金流时点与收益率曲线平移等假设 [2][4]。 [1][2]

## 直觉

把价格—收益率曲线想成一条滑梯：久期是当前位置的坡度，凸性是滑梯弯曲的方向；陡坡让你在利率下降时滑得更远，而弯曲使“上坡损失”小于“下坡收益”，形成不对称保护。 [2][3]

## 正式表达

二阶近似写作 $\frac{\Delta P}{P} \approx -D^* \Delta y + \frac{1}{2} C (\Delta y)^2$，其中 $D^*$ 为修正久期，$C$ 为凸性，$\Delta y$ 为收益率变化。若 $D^*=5$、$C=0.6$、$\Delta y=+1\%$，线性项为 −5.0%，凸性项为 +0.03%，净价格变化约 −4.97%；若 $\Delta y=-1\%$，则约 +5.03%。数值为教学假设，不是某只债券的实测 [1][3][5]。 [3][4]

把上述机制落到本文链条，可写成「收益率变动 → 久期线性近似 → 凸性修正 → 债券价格与免疫」。下文的教学算例以「基准小幅变动」为参照，列出「利率急升」「基准小幅变动」「利率下降凸性受益」「免疫组合失效」四种情景（68/100/108/52 债券价格指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「收益率变动 → 久期线性近似 → 凸性修正 → 债券价格与免疫」。下文的教学算例以「基准小幅变动」为参照，列出「利率急升」「基准小幅变动」「利率下降凸性受益」「免疫组合失效」四种情景（68/100/108/52 债券价格指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「收益率变动 → 久期线性近似 → 凸性修正 → 债券价格与免疫」。下文的教学算例以「基准小幅变动」为参照，列出「利率急升」「基准小幅变动」「利率下降凸性受益」「免疫组合失效」四种情景（68/100/108/52 债券价格指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「收益率变动 → 久期线性近似 → 凸性修正 → 债券价格与免疫」。下文的教学算例以「基准小幅变动」为参照，列出「利率急升」「基准小幅变动」「利率下降凸性受益」「免疫组合失效」四种情景（68/100/108/52 债券价格指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「收益率变动 → 久期线性近似 → 凸性修正 → 债券价格与免疫」。下文的教学算例以「基准小幅变动」为参照，列出「利率急升」「基准小幅变动」「利率下降凸性受益」「免疫组合失效」四种情景（68/100/108/52 债券价格指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「收益率变动 → 久期线性近似 → 凸性修正 → 债券价格与免疫」。下文的教学算例以「基准小幅变动」为参照，列出「利率急升」「基准小幅变动」「利率下降凸性受益」「免疫组合失效」四种情景（68/100/108/52 债券价格指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

把上述机制落到本文链条，可写成「收益率变动 → 久期线性近似 → 凸性修正 → 债券价格与免疫」。下文的教学算例以「基准小幅变动」为参照，列出「利率急升」「基准小幅变动」「利率下降凸性受益」「免疫组合失效」四种情景（68/100/108/52 债券价格指数点）；这些数值只演示条件如何经由各环节传到结果，不是实测数据。

## 适用条件

适用条件包括：收益率曲线平行移动、现金流固定、无违约与流动性冲击、再投资按同一收益率进行。若曲线扭曲、信用利差扩大、嵌入期权改变现金流或通胀上升，久期与凸性匹配会失效；长久期与高凸性在利率快速上行时仍可能带来显著净值回撤 [3][4]。 [4][5]

## 例子与计算

假设一只 10 年期债券修正久期 8 年、凸性 70。收益率上升 100 个基点，久期估算价格下跌 8%，加上凸性修正后实际跌幅略小；收益率下降 100 个基点时涨幅略大于 8%。若资产负债久期匹配只做到一阶，利率大幅变动或现金流重构时免疫会失效。

| 情景 | 数值（债券价格指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 利率急升 | 68 | -32 | -32.0% |
| 基准小幅变动 | 100 | 0 | 0.0% |
| 利率下降凸性受益 | 108 | +8 | 8.0% |
| 免疫组合失效 | 52 | -48 | -48.0% |

以基准小幅变动（100 债券价格指数点）为参照，利率下降凸性受益为 108，差值为 108 − 100 = +8（债券价格指数点），相对变化为 (+8 ÷ 100) × 100% = 8.0%；免疫组合失效为 52，相对基准差值为 52 − 100 = -48（债券价格指数点），相对变化为 (-48 ÷ 100) × 100% = -48.0%。久期是一阶利率敏感度，凸性决定大幅变动时的非线性；债券组合管理要同时看现金流匹配、再投资风险和凸性成本。

《债券凸性与久期缺口：价格—收益率非线性、免疫与局限》表中的数值和百分比是在债券价格指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是认为“久期相同就风险相同”或“凸性越大越好没代价”。凸性保护需要付出更高价格或更低收益率；不同债券的收益率口径、应计利息、信用与流动性风险不同，不能只凭一个久期数字比较。 [1][5]

## 关联

- 先修：FIN-010（单利与复利）；关联阅读：MKT-004（债券的权利与现金流）、MKT-038（信用利差、久期与违约回收）。

## 图解

下面四幅图依次给出《债券凸性与久期缺口：价格—收益率非线性、免疫与局限》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组债券价格指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="mkt-078-zh-1-title mkt-078-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-078-zh-1-title">债券凸性与久期缺口：价格—收益率非线性、免疫与局限 图 1</title>
    <desc id="mkt-078-zh-1-desc">图 1 展示《债券凸性与久期缺口：价格—收益率非线性、免疫与局限》的机制链：收益率变动、久期线性近似、凸性修正、债券价格与免疫；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">收益率变动</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">久期线性近似</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">凸性修正</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">债券价格与免疫</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">收益率变动 → 久期线性近似 → 凸性修正 → 债券价格与免疫</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「收益率变动」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-078-zh-2-title mkt-078-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-078-zh-2-title">债券凸性与久期缺口：价格—收益率非线性、免疫与局限 图 2</title>
    <desc id="mkt-078-zh-2-desc">图 2 为《债券凸性与久期缺口：价格—收益率非线性、免疫与局限》教学算例的情景对照：利率急升 68、基准小幅变动 100、利率下降凸性受益 108、免疫组合失效 52，单位 债券价格指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">利率急升</text>
    <rect x="180" y="68" width="107" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="293" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">68</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准小幅变动</text>
    <rect x="180" y="112" width="157" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="343" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">利率下降凸性受益</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">108</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">免疫组合失效</text>
    <rect x="180" y="200" width="82" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="268" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">52</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（68 / 100 / 108 / 52）。单位：债券价格指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-078-zh-3-title mkt-078-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-078-zh-3-title">债券凸性与久期缺口：价格—收益率非线性、免疫与局限 图 3</title>
    <desc id="mkt-078-zh-3-desc">图 3 复核《债券凸性与久期缺口：价格—收益率非线性、免疫与局限》教学算例的四个情景数值：利率急升 68、基准小幅变动 100、利率下降凸性受益 108、免疫组合失效 52，基准 100，单位 债券价格指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="146" width="56" height="74" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="139" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">68</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">利率急升</text>
    <rect x="145" y="77" width="56" height="143" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="70" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准小幅变</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">动</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">108</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">利率下降凸</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">性受益</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">52</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">免疫组合失</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">效</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：债券价格指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-078-zh-4-title mkt-078-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-078-zh-4-title">债券凸性与久期缺口：价格—收益率非线性、免疫与局限 图 4</title>
    <desc id="mkt-078-zh-4-desc">图 4 以两栏列出《债券凸性与久期缺口：价格—收益率非线性、免疫与局限》的适用条件与失效边界：左栏为「收益率变动」「久期线性近似」「凸性修正」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「收益率变动」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「久期线性近似」到「凸性修正」的传递</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③久期是一阶利率敏感度，凸性决定大幅变</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">动时的非线性</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「债券价格与免疫」的度量口径或样本改</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「久期线性近似」被外部冲击替代，观察</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">不到「凸性修正」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「收益率变动」→「债券价格与免疫」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「收益率变动」到「债券价格与免疫」的关系写成条件链。若只看到「收益率变动」改善就断言「债券价格与免疫」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「利率急升」与「利率下降凸性受益」两种情景：久期线性近似和凸性修正分别如何变化，进而把债券价格与免疫推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（利率下降凸性受益）。** 本文算例给出利率急升 68、基准小幅变动 100、利率下降凸性受益 108、免疫组合失效 52（单位：债券价格指数点）。计算利率下降凸性受益相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（免疫组合失效）。** 计算免疫组合失效 52 与利率急升 68 的差值和倍数（倍数保留两位小数），再计算免疫组合失效相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是OpenStax, Rice University的《Principles of Finance》。它能为本文关于「收益率变动」或「久期线性近似」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 68、100、108、52（利率急升、基准小幅变动、利率下降凸性受益、免疫组合失效；单位：债券价格指数点）。这些数字属于什么证据类型？如果一份报告写“免疫组合失效情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“久期是一阶利率敏感度，凸性决定大幅变动时的非线性；债券组合管理要同时看现金流匹配、再投资风险和凸性成本。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 MKT-004《债券的权利与现金流》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「久期线性近似→凸性修正」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「债券价格与免疫」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“久期是一阶利率敏感度，凸性决定大幅变动时的非线性；债券组合管理要同时看现金流匹配、再投资风险和凸性成本。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景免疫组合失效（52 债券价格指数点）误写成实测数据。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「收益率变动」→「久期线性近似」→「凸性修正」→「债券价格与免疫」；若「久期线性近似」或「凸性修正」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「利率急升」情景下，久期线性近似与凸性修正的组合使债券价格与免疫为 68（债券价格指数点）；在「利率下降凸性受益」情景下二者改善，债券价格与免疫升至 108。若久期线性近似被外部制度或价格因素抵消，或凸性修正无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 108 − 100 = +8（债券价格指数点）；相对变化 (+8 ÷ 100) × 100% = 8.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 52 − 68 = -16（债券价格指数点）；倍数 52 ÷ 68 ≈ 0.76；相对基准 (52 − 100) ÷ 100 × 100% = -48.0%。四个情景中最低的是免疫组合失效（52），最高的是利率下降凸性受益（108）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「收益率变动」「久期线性近似」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「凸性修正」到「债券价格与免疫」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按债券价格指数点口径构造的教学情景：免疫组合失效取 52”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（债券价格与免疫）；②单位（债券价格指数点）与基准情景（基准小幅变动，基准值 100）；③四个情景标签及取值（利率急升、基准小幅变动、利率下降凸性受益、免疫组合失效）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「收益率变动」之外的外部冲击同时改变了「久期线性近似」与「债券价格与免疫」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「凸性修正」的度量失真。可检验含义：控制外部冲击或更换数据口径后，债券价格与免疫的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「久期线性近似」和「凸性修正」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的债券价格指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「久期线性近似」的运作方式是否相同；②「凸性修正」的约束、成本或制度条件是否可比；③债券价格指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“久期是一阶利率敏感度，凸性决定大幅变动时的非线性；债券组合管理要同时看现金流匹配、再投资风险和凸性成本。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（债券价格指数点）、基准（基准小幅变动，基准值 100）与四个情景标签；③独立复算差值和百分比（如 108 − 100 = +8，8.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Principles of Finance（OpenStax, Rice University） | 核对「收益率变动」与「久期线性近似」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)（FRED） | 核对「久期线性近似」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] 10-Year minus 2-Year Treasury Constant Maturity (T10Y2Y)（FRED） | 核对「凸性修正」到「债券价格与免疫」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] History of the Treasury（U.S. Department of the Treasury） | 提供「债券价格与免疫」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] BIS statistics（BIS） | 补充「收益率变动」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |

《债券凸性与久期缺口：价格—收益率非线性、免疫与局限》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

以下资料照片用于补充文中讨论的对象、机构或历史背景，均来自允许商业复用与改编的开放许可来源；照片只作辅助说明，不替代正文解释与数据图。

<div data-photo="PH-FIN-005-01"></div>

## 来源

1. Dahlquist, Julie; Knight, Rainford; Cooper, E. Bracy; et al.. *Principles of Finance*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/1-why-it-matters>（访问日期：2026-12-22）
2. Federal Reserve Bank of St. Louis. *Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)*. FRED. <https://fred.stlouisfed.org/series/DGS10>（访问日期：2026-12-22）
3. Federal Reserve Bank of St. Louis. *10-Year minus 2-Year Treasury Constant Maturity (T10Y2Y)*. FRED. <https://fred.stlouisfed.org/series/T10Y2Y>（访问日期：2026-12-22）
4. U.S. Department of the Treasury. *History of the Treasury*. U.S. Department of the Treasury. <https://home.treasury.gov/about/general-information/history>（访问日期：2026-12-22）
5. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-12-22）
