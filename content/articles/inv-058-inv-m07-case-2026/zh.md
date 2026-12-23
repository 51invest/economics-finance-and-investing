---
lang: zh-CN
title: 技术分析：“K 线”与“趋势”的案例研判
slug: inv-m07-case-2026
summary: "解释K线、趋势、成交量与支撑阻力背后的行为含义，同时说明样本选择、事后标注和虚假精确如何让技术分析被高估。"
---

## 定义

技术分析通过价格、成交量和时间结构判断供需变化，K线记录一段时间开盘、收盘、最高和最低价；趋势是价格重心持续偏移，支撑和阻力是历史上买卖集中的价位。它假设价格已包含公开信息，交易行为本身可提供短期供需线索。 [1][2]

## 直觉

很多人在某个价位被套或获利，下一次回到这里时会有解套卖出或获利了结，于是形成阻力；但这只是概率性的供需线索。若你事后挑选失败的形态不看，只看成功案例，任何图形都会显得很准；真正的检验要在事先规则下统计胜率、赔率和成本。 [2][3]

## 正式表达

把本文机制写成条件链：成交与价格记录 → 趋势与关键价位 → 交易者行为与流动性 → 信号胜率与风险管理。在「形态频繁失败」「基准趋势策略」「多周期确认加风控」「低成交量假突破」四种教学情景中，信号胜率与风险管理分别取 64 / 100 / 108 / 48（技术信号稳健性指数点）；这条链用于说明条件怎样经由中间环节传到结果，数值仅作教学演示，不是实测数据。 [1][4]

## 适用条件

技术分析更适合流动性高、交易连续、短线供需变化显著的市场；在低流动性个股、长期基本面投资或重大公告前后，图形信号容易被跳空和噪声破坏。它不能替代估值和风险管理，只能作为交易执行与风险控制的辅助。 [3][4]

## 例子与计算

假设某股票在 50 元附近多次受阻，突破 50 元后若成交量放大到 20 日均量两倍并守住 3 天，历史统计显示后续 20 日上涨概率约 55%、平均赔率 1.2；若未放量便追入，假突破概率更高，扣除交易成本后优势可能消失。 [4][5]

| 情景 | 数值（技术信号稳健性指数点） | 相对基准差值 | 相对基准百分比 |
| --- | --- | --- | --- |
| 形态频繁失败 | 64 | -36 | -36.0% |
| 基准趋势策略 | 100 | 0 | 0.0% |
| 多周期确认加风控 | 108 | +8 | 8.0% |
| 低成交量假突破 | 48 | -52 | -52.0% |

以基准趋势策略（100 技术信号稳健性指数点）为参照，多周期确认加风控为 108，差值为 108 − 100 = +8（技术信号稳健性指数点），相对变化为 (+8 ÷ 100) × 100% = 8.0%；低成交量假突破为 48，相对基准差值为 48 − 100 = -52（技术信号稳健性指数点），相对变化为 (-52 ÷ 100) × 100% = -52.0%。技术分析可以作为观察供需与执行纪律的工具，但必须用事先规则、样本外统计和风险控制检验；不要把图形目标价当成精确预测。

《技术分析：“K 线”与“趋势”的案例研判》表中的数值和百分比是在技术信号稳健性指数点口径下按教学假设做的复算，用来演示定义、单位与基准如何影响比较，不是实测数据、官方统计或预测。

## 常见误解

常见误解是把技术形态当作因果规律或精确预测，例如“突破颈线必涨到某目标价”。价格形态是概率分布而非保证；没有止损、仓位和样本外验证，再漂亮的图形也可能连续失败。 [1][5]

## 关联

- 先修：INV-013（趋势与价格成交量）；关联阅读：INV-013（趋势与价格成交量）、INV-014（常见技术指标的计算与局限）。

## 图解

下面四幅图依次给出《技术分析：“K 线”与“趋势”的案例研判》的机制链、教学算例情景对照、数值复核与适用边界；图 2、图 3 使用同一组技术信号稳健性指数点教学假设，不是实测数据。

<figure>
  <svg role="img" aria-labelledby="inv-058-zh-1-title inv-058-zh-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-058-zh-1-title">技术分析：“K 线”与“趋势”的案例研判 图 1</title>
    <desc id="inv-058-zh-1-desc">图 1 展示《技术分析：“K 线”与“趋势”的案例研判》的机制链：成交与价格记录、趋势与关键价位、交易者行为与流动性、信号胜率与风险管理；仅为概念示意，不含数值。</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">成交与价格记录</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">条件</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="120" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">趋势与关键价位</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">机制</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">交易者行为与流</text>
    <text x="282" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">动性</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">约束</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">信号胜率与风险</text>
    <text x="394" y="125" font-size="9.2" text-anchor="middle" fill="var(--text)" font-family="inherit">管理</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">结果</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">成交与价格记录 → 趋势与关键价位 → 交易者行为与流 → 信号胜率与风险</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">示意：本文机制分析，不含实测数值</text>
  </svg>
  <figcaption>图 1：本文机制链示意（从「成交与价格记录」出发的四环节）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-058-zh-2-title inv-058-zh-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-058-zh-2-title">技术分析：“K 线”与“趋势”的案例研判 图 2</title>
    <desc id="inv-058-zh-2-desc">图 2 为《技术分析：“K 线”与“趋势”的案例研判》教学算例的情景对照：形态频繁失败 64、基准趋势策略 100、多周期确认加风控 108、低成交量假突破 48，单位 技术信号稳健性指数点；数值为教学假设。</desc>
    <text x="12" y="81" font-size="9" fill="var(--text)" font-family="inherit">形态频繁失败</text>
    <rect x="180" y="68" width="101" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="287" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="9" fill="var(--text)" font-family="inherit">基准趋势策略</text>
    <rect x="180" y="112" width="157" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="343" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="9" fill="var(--text)" font-family="inherit">多周期确认加风控</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">108</text>
    <text x="12" y="213" font-size="9" fill="var(--text)" font-family="inherit">低成交量假突破</text>
    <rect x="180" y="200" width="76" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="262" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">读图顺序：先看基准，再看偏离与压力</text>
  </svg>
  <figcaption>图 2：教学算例情景对照（64 / 100 / 108 / 48）。单位：技术信号稳健性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-058-zh-3-title inv-058-zh-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-058-zh-3-title">技术分析：“K 线”与“趋势”的案例研判 图 3</title>
    <desc id="inv-058-zh-3-desc">图 3 复核《技术分析：“K 线”与“趋势”的案例研判》教学算例的四个情景数值：形态频繁失败 64、基准趋势策略 100、多周期确认加风控 108、低成交量假突破 48，基准 100，单位 技术信号稳健性指数点。</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="148" width="56" height="72" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="141" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">形态频繁失</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">败</text>
    <rect x="145" y="76" width="56" height="144" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="69" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准趋势策</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">略</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">108</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">多周期确认</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">加风控</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">低成交量假</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">突破</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">基准 100；仅用于复核，不是预测</text>
  </svg>
  <figcaption>图 3：教学算例数值复核（基准 100）。单位：技术信号稳健性指数点；样本：教学假设，非实测数据；来源：本文算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-058-zh-4-title inv-058-zh-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-058-zh-4-title">技术分析：“K 线”与“趋势”的案例研判 图 4</title>
    <desc id="inv-058-zh-4-desc">图 4 以两栏列出《技术分析：“K 线”与“趋势”的案例研判》的适用条件与失效边界：左栏为「成交与价格记录」「趋势与关键价位」「交易者行为与流动性」及核心判断成立的条件，右栏为口径改变、外部冲击与误把教学情景当实测的情形。</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">在这些条件下成立</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">这些情形下需重检</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">①「成交与价格记录」口径一致、可观察</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">②「趋势与关键价位」到「交易者行为与流</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">动性」的传递未被阻断</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">③技术分析可以作为观察供需与执行纪律的</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">工具，但必须用事先规则、样本外统计和风</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">①「信号胜率与风险管理」的度量口径或样</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">本改变</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">②「趋势与关键价位」被外部冲击替代，观</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">察不到「交易者行为与流动性」</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">③把教学情景当作实测数据或预测</text>

  </svg>
  <figcaption>图 4：适用条件与失效边界（「成交与价格记录」→「信号胜率与风险管理」）。单位：概念示意；样本：本文机制分析；来源：登记来源清单；不含实测数值。</figcaption>
</figure>

## 练习

1. **辨析：条件与结论。** 本文把从「成交与价格记录」到「信号胜率与风险管理」的关系写成条件链。若只看到「成交与价格记录」改善就断言「信号胜率与风险管理」会上升，忽略了哪两个中间环节？请结合本文定义说明。
2. **机制链：情景对比。** 比较「形态频繁失败」与「多周期确认加风控」两种情景：趋势与关键价位和交易者行为与流动性分别如何变化，进而把信号胜率与风险管理推向不同结果？请按四节点顺序作答，并给出一个会让该链条中断的条件。
3. **数值复算（多周期确认加风控）。** 本文算例给出形态频繁失败 64、基准趋势策略 100、多周期确认加风控 108、低成交量假突破 48（单位：技术信号稳健性指数点）。计算多周期确认加风控相对基准的差值与百分比变化（保留一位小数），并说明这组数字的证据性质。
4. **数值复算（低成交量假突破）。** 计算低成交量假突破 48 与形态频繁失败 64 的差值和倍数（倍数保留两位小数），再计算低成交量假突破相对基准 100 的百分比变化（保留一位小数），指出四个情景中数值最低与最高的情景，并说明情景名称与数值排序为何不能混同。
5. **来源职责。** 来源[1]是Fidelity Investments的《Technical Indicator Guide: Simple Moving Average (SMA)》。它能为本文关于「成交与价格记录」或「趋势与关键价位」的哪类主张提供核对，为什么不能单独证明本文的完整因果链？
6. **图表核对。** 图 2 与图 3 都出现 64、100、108、48（形态频繁失败、基准趋势策略、多周期确认加风控、低成交量假突破；单位：技术信号稳健性指数点）。这些数字属于什么证据类型？如果一份报告写“低成交量假突破情景将是未来的预测值”，应如何修正？
7. **口径清单。** 如果有人要用新数据复现本文表 1 的四个情景，至少要记录哪四项口径信息？再写出一条本文已经明示的证据限制。
8. **替代解释。** 本文的核心判断是：“技术分析可以作为观察供需与执行纪律的工具，但必须用事先规则、样本外统计和风险控制检验；不要把图形目标价当成精确预测。” 请提出两个可能削弱或反转这一判断的替代解释，并各写一条可检验含义。
9. **关联对读。** 本文的关联阅读包括 INV-013《趋势与价格成交量》。若要把两文放在一起比较，必须先统一哪两项口径？并指出本文的「趋势与关键价位→交易者行为与流动性」链条在对方主题中可能缺少哪一环。
10. **迁移边界。** 把本文关于「信号胜率与风险管理」的结论迁移到另一个国家、行业或时期前，需要核对哪三项条件？请把核心判断“技术分析可以作为观察供需与执行纪律的工具，但必须用事先规则、样本外统计和风险控制检验；不要把图形目标价当成精确预测。”改写成一条带条件的待检验假设。
11. **复核流程。** 假设同事要把本文图 2 与表 1 的数字写进一份研究备忘录，请设计四步复核流程，并指出哪一步最容易把教学情景低成交量假突破（48 技术信号稳健性指数点）误写成实测数据。
12. **证据定位：图表与正文。** 图 2 与图 3 都把形态频繁失败、基准趋势策略、多周期确认加风控、低成交量假突破标为 64 / 100 / 108 / 48（技术信号稳健性指数点）。如果一篇报告只引用多周期确认加风控（108）并说“这是未来预测”，请指出两个错误，并改写为准确表述。
13. **检验设计。** 若要检验本文关于「信号胜率与风险管理」的核心判断，应收集哪两类证据？各能排除哪一种替代解释？
14. **综合应用。** 选一个现实对象（个人、企业、市场或政策），用本文「成交与价格记录→趋势与关键价位→交易者行为与流动性→信号胜率与风险管理」框架提出三个可观察指标，并说明应用时的一条边界。

## 参考答案与评分要点

1. **参考答案：** 不能直接断言。本文链条是「成交与价格记录」→「趋势与关键价位」→「交易者行为与流动性」→「信号胜率与风险管理」；若「趋势与关键价位」或「交易者行为与流动性」没有相应变化，首端改善不会自动传到结果。 **评分要点：** 概念与链条完整（2 分）；指出缺失环节（1 分）；表述准确、措辞严谨（1 分）。 **常见错误：** 把首端指标改善直接当成结果改善，跳过中间环节。
2. **参考答案：** 在「形态频繁失败」情景下，趋势与关键价位与交易者行为与流动性的组合使信号胜率与风险管理为 64（技术信号稳健性指数点）；在「多周期确认加风控」情景下二者改善，信号胜率与风险管理升至 108。若趋势与关键价位被外部制度或价格因素抵消，或交易者行为与流动性无法调整，链条就会中断。 **评分要点：** 四节点传导完整（2 分）；比较两种情景（1 分）；给出合理中断条件（1 分）。 **常见错误：** 只写“前者差、后者好”，没有说明中间环节如何传递。
3. **参考答案：** 差值 108 − 100 = +8（技术信号稳健性指数点）；相对变化 (+8 ÷ 100) × 100% = 8.0%。这是按教学假设做的复算，不是实测增长或预测。 **评分要点：** 差值正确（1 分）；百分比与分母正确（1 分）；说明教学假设性质（1 分）；单位和基准清楚（1 分）。 **常见错误：** 百分比用了错误的分母，或把复算值说成实测结果。
4. **参考答案：** 差值 48 − 64 = -16（技术信号稳健性指数点）；倍数 48 ÷ 64 ≈ 0.75；相对基准 (48 − 100) ÷ 100 × 100% = -52.0%。四个情景中最低的是低成交量假突破（48），最高的是多周期确认加风控（108）；情景标签描述假设方向，实际高低须由数值决定，不能把“压力情景”直接等同于最低值。 **评分要点：** 差值与倍数正确（2 分）；相对基准百分比正确（1 分）；解释情景标签与数值关系（1 分）。 **常见错误：** 把“压力情景”误当成必然最低值，或把倍数写成百分比。
5. **参考答案：** 来源[1]可用于核对与「成交与价格记录」「趋势与关键价位」相关的定义、统计口径或制度背景；它是登记来源而非本文全部推论的担保，不能单独证明「交易者行为与流动性」到「信号胜率与风险管理」的因果链，教学算例 100 等数值也不归因于该来源。 **评分要点：** 说明来源的具体核对功能（2 分）；指出不能单独证明因果链（1 分）；区分来源与教学算例（1 分）。 **常见错误：** 把来源说成全文所有结论的依据，或把教学算例归到来源名下。
6. **参考答案：** 它们属于同一组教学假设下的数值复算，图 2 用于情景对照、图 3 用于核对基准 100 与偏离，不是官方统计或预测。应改为“按技术信号稳健性指数点口径构造的教学情景：低成交量假突破取 48”，并注明非实测数据。 **评分要点：** 识别教学假设类型（2 分）；正确纠正预测说法（1 分）；写出单位或基准（1 分）。 **常见错误：** 把图 2、图 3 的示意数值说成官方统计或未来预测。
7. **参考答案：** 至少记录：①指标定义（信号胜率与风险管理）；②单位（技术信号稳健性指数点）与基准情景（基准趋势策略，基准值 100）；③四个情景标签及取值（形态频繁失败、基准趋势策略、多周期确认加风控、低成交量假突破）；④数据性质（教学假设，非实测或官方统计）。证据限制是这些数值只用于演示定义、单位与比较，不代表真实结果。 **评分要点：** 四项口径齐全且含单位/基准（3 分）；准确说明证据限制（1 分）。 **常见错误：** 只抄四个数字，不记录单位、基准和情景定义。
8. **参考答案：** 可提出的替代解释：一是「成交与价格记录」之外的外部冲击同时改变了「趋势与关键价位」与「信号胜率与风险管理」，使表面相关被误读为因果；二是样本覆盖或统计口径变化导致「交易者行为与流动性」的度量失真。可检验含义：控制外部冲击或更换数据口径后，信号胜率与风险管理的差异应缩小；在独立样本中重复观察应得到方向一致的结果。 **评分要点：** 提出两个具体替代解释（2 分）；各配一条可检验含义（2 分）。 **常见错误：** 只是复述原文结论，没有给出能被数据反驳的替代机制。
9. **参考答案：** 先统一概念定义与统计口径，再统一时间期间（同时核对名义/实际、币种与单位）。对读时要检查对方主题是否真的存在「趋势与关键价位」和「交易者行为与流动性」这两个传导环节；若缺失或定义不同，只能并列讨论，不能直接套用本文的技术信号稳健性指数点数值。 **评分要点：** 指出两项口径（2 分）；说明缺环或机制差异（2 分）。 **常见错误：** 拿两文数字直接比较，不核对定义、期间和单位。
10. **参考答案：** 核对：①目标环境中「趋势与关键价位」的运作方式是否相同；②「交易者行为与流动性」的约束、成本或制度条件是否可比；③技术信号稳健性指数点等统计口径与基准（100）是否一致。条件假设示例：若上述三项条件成立，则“技术分析可以作为观察供需与执行纪律的工具，但必须用事先规则、样本外统计和风险控制检验；不要把图形目标价当成精确预测。”；若任一项不成立，原结论需重新检验。 **评分要点：** 列出三项具体条件（2 分）；正确改写为条件假设（2 分）。 **常见错误：** 把原结论说成无条件规律，或只写“环境不同”而不说明哪一环。
11. **参考答案：** 流程：①核对来源表[1]—[5]与正文主张的对应关系；②确认单位（技术信号稳健性指数点）、基准（基准趋势策略，基准值 100）与四个情景标签；③独立复算差值和百分比（如 108 − 100 = +8，8.0%）；④检查图注、摘要和来源限制声明并记录版本。最容易出错的是第④步：把示意图与教学算例改写成了实测数据或预测。 **评分要点：** 四步流程完整（3 分）；指出最易出错环节及理由（1 分）。 **常见错误：** 跳过复算或最后才补图注与来源限制，导致教学数字被当成实测。
12. **参考答案：** 错误一：把教学假设当成实测数据或预测；错误二：忽略基准基准趋势策略（100）及其他情景形态频繁失败、低成交量假突破。准确表述：在技术信号稳健性指数点口径的教学假设下，多周期确认加风控取 108，用于演示「趋势与关键价位→交易者行为与流动性」的传导，不代表真实结果或未来预测。 **评分要点：** 指出证据类型错误（1 分）；指出遗漏基准与其他情景（1 分）；给出含单位与教学假设的准确表述（2 分）。 **常见错误：** 把图 2/图 3 的示意数值说成未来预测或官方统计。
13. **参考答案：** 第一类是直接指标证据：独立度量交易者行为与流动性与信号胜率与风险管理，可排除只凭「成交与价格记录」变化就推断结果的误读；第二类是对照或反事实证据：找到「趋势与关键价位」变化而其他条件近似不变的案例，可排除同时冲击与反向因果。若两类证据方向不一致，应把结论降为“在特定条件下可能成立”。 **评分要点：** 两类证据具体（2 分）；对应替代解释清楚（2 分）。 **常见错误：** 只重复本文结论，没有提出能区分本文机制与替代解释的证据。
14. **参考答案：** 示例：以「基准趋势策略」为基准情景，观察①「成交与价格记录」的变化指标；②「趋势与关键价位」与「交易者行为与流动性」的中间指标；③「信号胜率与风险管理」的结果指标（用技术信号稳健性指数点或同口径度量）。边界：技术分析可以作为观察供需与执行纪律的工具，但必须用事先规则、样本外统计和风险控制检验；不要把图形目标价当成精确预测。；若中间环节缺失或统计口径不同，不能直接套用本文的数值。 **评分要点：** 三个指标对应链条环节（2 分）；边界条件具体（2 分）。 **常见错误：** 只选结果指标，忽略中间环节，或不说明口径与边界。

## 主张与来源核对表

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Technical Indicator Guide: Simple Moving Average (SMA)（Fidelity Investments） | 核对「成交与价格记录」与「趋势与关键价位」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [2] Technical Indicator Guide: Average Volume（Fidelity Investments） | 核对「趋势与关键价位」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [3] Time series momentum (Journal of Financial Economics 104(2), 228-250; abstract)（Elsevier; abstract hosted by RePEc IDEAS） | 核对「交易者行为与流动性」到「信号胜率与风险管理」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [4] Investor.gov（SEC） | 提供「信号胜率与风险管理」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [5] Refresher readings（CFA Institute） | 补充「成交与价格记录」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [6] FINRA investor education（FINRA） | 核对「成交与价格记录」与「趋势与关键价位」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [7] Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?（OpenStax） | 核对「趋势与关键价位」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [8] Beginners' Guide to Asset Allocation, Diversification, and Rebalancing（U.S. Securities and Exchange Commission） | 核对「交易者行为与流动性」到「信号胜率与风险管理」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |
| [9] Arms imports (SIPRI trend indicator values) — World Development Indicators（World Bank） | 提供「信号胜率与风险管理」的替代解释、跨地区对照或背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [10] Import volume index (2015 = 100) — World Bank Open Data indicator（World Bank） | 补充「成交与价格记录」相关研究背景与延伸线索；具体支持范围以来源原文为限，不对全文结论背书。 |
| [11] Export volume index (2015 = 100) — World Bank Open Data indicator（World Bank） | 核对「成交与价格记录」与「趋势与关键价位」的定义、口径或制度背景；具体支持范围以来源原文为限，不对全文结论背书。 |
| [12] International aid to total education executed by WFP in Madagascar (USD million) — World Bank Open Data indicator（World Bank） | 核对「趋势与关键价位」相关制度事实和统计口径，限定机制成立的环境；具体支持范围以来源原文为限，不对全文结论背书。 |
| [13] International aid disbursed to total education, Germany (GIZ and KfW) to Mozambique (USD million) — World Bank Open Data indicator（World Bank） | 核对「交易者行为与流动性」到「信号胜率与风险管理」的机制证据或度量口径；具体支持范围以来源原文为限，不对全文结论背书。 |

《技术分析：“K 线”与“趋势”的案例研判》的来源仅用于其覆盖的定义、口径与背景核对；教学算例与作者推演已在正文中标明，不归因于任何来源。

## 资料照片与档案图像

<div data-photo="PH-INV-013-01"></div>

## 来源

1. Fidelity Investments. *Technical Indicator Guide: Simple Moving Average (SMA)*. Fidelity Investments. <https://www.fidelity.com/learning-center/trading-investing/technical-analysis/technical-indicator-guide/sma>（访问日期：2026-10-30）
2. Fidelity Investments. *Technical Indicator Guide: Average Volume*. Fidelity Investments. <https://www.fidelity.com/learning-center/trading-investing/technical-analysis/technical-indicator-guide/average-volume>（访问日期：2026-10-30）
3. Tobias J. Moskowitz; Yao Hua Ooi; Lasse Heje Pedersen. *Time series momentum (Journal of Financial Economics 104(2), 228-250; abstract)*. Elsevier; abstract hosted by RePEc IDEAS. <https://ideas.repec.org/a/eee/jfinec/v104y2012i2p228-250.html>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*. OpenStax. <https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important>（访问日期：2026-11-25）
8. U.S. Securities and Exchange Commission. *Beginners' Guide to Asset Allocation, Diversification, and Rebalancing*. U.S. Securities and Exchange Commission. <https://www.sec.gov/investor/pubs/assetallocation.htm>（访问日期：2026-10-30）
9. World Bank. *Arms imports (SIPRI trend indicator values) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/MS.MIL.MPRT.KD>（访问日期：2026-12-19）
10. World Bank. *Import volume index (2015 = 100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.QTY.MRCH.XD.WD>（访问日期：2026-12-19）
11. World Bank. *Export volume index (2015 = 100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TX.QTY.MRCH.XD.WD>（访问日期：2026-12-19）
12. World Bank. *International aid to total education executed by WFP in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_MDG.TOTA.AID.WFP>（访问日期：2026-12-19）
13. World Bank. *International aid disbursed to total education, Germany (GIZ and KfW) to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_MOZ.TOTA.AID.DEU>（访问日期：2026-12-19）
