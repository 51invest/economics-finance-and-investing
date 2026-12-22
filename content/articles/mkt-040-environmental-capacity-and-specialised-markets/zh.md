---
lang: zh-CN
title: 环境容量与专业市场：碳、水与天气如何定价
slug: environmental-capacity-and-specialised-markets
summary: >-
  环境容量是一种稀缺资源：排放权、水权、天气风险都可以被计量、分配和交易。专业市场把“谁有权用多少、谁承担天气损失”变成价格，但价格是否有效，取决于配额、监测和履约制度。
---

## 定义

**环境容量**（environmental capacity）是生态系统能吸收或承受的排放、取水和天气冲击的上限。**碳市场**把排放权做成可交易的配额；**水权**把取水或用水份额分配给用户；**天气衍生品**把温度、降雨或风速的偏差变成赔付。三者共同点是把原本没有价格的环境约束变成可计价的权利或合约[1]。

## 直觉

把环境容量想成一张有限的自助餐券：总量固定，谁用得多，谁就要从别人手里买券。碳市场是“排放券”，水权是“取水券”，天气衍生品则像“下雨保险”：不下雨就赔，下雨就不赔。价格告诉使用者“多用的代价”，但券的总量和分配规则决定公平与效率。

## 正式表达

设配额总量为 \(Cap\)，实际排放为 \(E\)，边际减排成本为 \(MAC\)。均衡时：

$$
MAC = P_{permit}
$$

若 \(E > Cap\)，缺口 \(E - Cap\) 需要购买配额或减排；若减排成本低于配额价格，企业会选择减排。碳价因此不是“政府定价”，而是配额稀缺性与减排成本的交点[2]。

## 适用条件

第一，总量上限明确；第二，排放或取水可监测、可核查；第三，配额分配规则稳定；第四，履约与惩罚有效；第五，市场流动性足够；第六，跨期 borrowing 与 offset 规则清楚。缺一项，价格就可能失真。

## 例子

假设配额 100 吨、实际排放 120 吨，缺口 20 吨；企业减排成本 20 元/吨，配额价格 20 元/吨。此时减排与买配额成本相同；若配额价格升到 30 元，企业更愿意减排。若监测缺失，实际排放可能被低报，配额就不再稀缺。

## 常见误解

第一，“碳价越高越环保”：价格高可能来自配额过紧或流动性不足。第二，“水权交易一定节水”：若权属不清，交易可能只是转移取水。第三，“天气衍生品能消除天气风险”：它转移的是财务损失，不是物理风险。第四，“市场能替代监管”：监测、履约和总量规则仍由政府或共同体提供[3]。

## 延伸判读

环境容量市场要回答三个分配问题：总量给谁、配额怎么发、监测谁来付。碳市场以 cap 定稀缺，边际减排成本决定价格；水权以取水份额定使用权，但流域生态约束使价格不能只反映取水成本；天气衍生品把温度或降水变成赔付，但基差和站点选择会改变对冲效果。判断市场是否有效，要看总量是否可信、监测是否连续、履约是否有惩罚、跨期规则是否允许储存和借用。少一项，价格就可能被策略性申报或局部短缺扭曲。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图表

<figure>
  <svg role="img" aria-labelledby="fig-mkt-040-1-title fig-mkt-040-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-040-1-title">配额缺口到碳价的机制链</title>
    <desc id="fig-mkt-040-1-desc">配额 100 吨 100，排放 120 吨 120，碳价 20 元 20。配额 100、排放 120 时缺口 20 吨；减排成本 20 元/吨对应碳价 20 元。单位：吨与元，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">MAC=Ppermit；缺口=120-100=20</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">配额 100 吨</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">100</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">总量</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">稀缺</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">排放 120 吨</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">120</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">监测</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">核查</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">碳价 20 元</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">20</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">减排成本</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">交易</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">碳价由配额稀缺与减排成本共同决定</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">配额 100、排放 120 时缺口 20 吨；减排成本 20 元/吨对应碳价 20 元</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：吨与元，数字为教学假设</text>
  </svg>
  <figcaption>图 1：配额 100 吨，排放 120 吨，碳价 20 元。配额 100、排放 120 时缺口 20 吨；减排成本 20 元/吨对应碳价 20 元。单位：吨与元，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-040-2-title fig-mkt-040-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-040-2-title">减排与买配额的成本算例</title>
    <desc id="fig-mkt-040-2-desc">减排与买配额的成本算例。减排：成本 20 元/吨，缺口 20 吨，选择 成本低；买配额：Cost 30 元/吨，Gap 20 吨，Choice 成本高。减排成本低于配额价格时企业减排；高于时买配额。单位：元与吨，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">20 元/吨 vs 30 元/吨</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">减排</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">成本</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">20 元/吨</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">缺口</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">20 吨</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">选择</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">成本低</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">买配额</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">成本</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">30 元/吨</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">缺口</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">20 吨</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">选择</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">成本高</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">减排成本低于配额价格时企业减排；高于时买配额</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：元与吨，数字为教学假设</text>
  </svg>
  <figcaption>图 2：减排与买配额的成本算例。减排：成本 20 元/吨，缺口 20 吨，选择 成本低；买配额：Cost 30 元/吨，Gap 20 吨，Choice 成本高。减排成本低于配额价格时企业减排；高于时买配额。单位：元与吨，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-040-3-title fig-mkt-040-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-040-3-title">碳市场与水权的制度对比</title>
    <desc id="fig-mkt-040-3-desc">碳市场与水权的制度对比。碳市场：标的 排放配额，监测 连续监测，难点 跨期与 offset；水权：标的 取水份额，监测 计量许可，难点 权属与生态。碳更易统一计量，水更受地域与生态约束；两者都需要履约制度。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">碳市场</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">标的</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">排放配额</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">监测</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">连续监测</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">难点</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">跨期与 offset</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">水权</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">标的</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">取水份额</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">监测</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">计量许可</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">难点</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">权属与生态</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">碳更易统一计量，水更受地域与生态约束；两者都需要履约制度</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：碳市场与水权的制度对比。碳市场：标的 排放配额，监测 连续监测，难点 跨期与 offset；水权：标的 取水份额，监测 计量许可，难点 权属与生态。碳更易统一计量，水更受地域与生态约束；两者都需要履约制度。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-040-4-title fig-mkt-040-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-040-4-title">环境市场有效的 6 个条件</title>
    <desc id="fig-mkt-040-4-desc">环境市场有效的 6 个条件。总量明确；可监测；分配稳定；履约有效；流动性足够；跨期规则清楚。6 项缺一，价格可能失真或市场失灵；是否有效取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对总量、监测、履约与流动性</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">总量明确</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">稀缺性</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">可监测</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">排放/取水</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">分配稳定</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">免费/拍卖</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">履约有效</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">惩罚</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">流动性足够</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">交易成本</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">跨期规则清楚</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">borrowing/offset</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项缺一，价格可能失真或市场失灵；是否有效取决于这些条件</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：环境市场有效的 6 个条件。总量明确；可监测；分配稳定；履约有效；流动性足够；跨期规则清楚。6 项缺一，价格可能失真或市场失灵；是否有效取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-mkt-040-energy-use-per-gdp-5-zh-t wbf-mkt-040-energy-use-per-gdp-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-mkt-040-energy-use-per-gdp-5-zh-t">单位 GDP 能耗：五国（1990—2024）</title>
<desc id="wbf-mkt-040-energy-use-per-gdp-5-zh-d">世界银行按 2021 年购买力平价不变价计算的单位 GDP 能源消耗，1990—2024 年五国完整年度数据，共 35 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,56.7 53.2,76.4 64.4,91.3 75.5,101.1 86.7,110.8 97.9,114.7 109.1,122.7 120.2,132.0 131.4,138.9 142.6,144.1 153.8,148.8 164.9,152.6 176.1,154.5 187.3,151.8 198.5,149.2 209.6,150.1 220.8,152.5 232.0,157.0 243.2,161.8 254.4,163.7 265.5,163.8 276.7,165.1 287.9,167.8 299.1,170.6 310.2,173.4 321.4,177.0 332.6,180.8 343.8,182.4 354.9,183.3 366.1,184.2 377.3,183.8 388.5,184.6 399.6,185.2 410.8,184.7 422.0,185.6"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,167.0 53.2,166.4 64.4,167.4 75.5,168.0 86.7,169.3 97.9,170.2 109.1,171.1 120.2,173.2 131.4,175.2 142.6,176.4 153.8,177.0 164.9,178.6 176.1,178.9 187.3,180.2 198.5,181.1 209.6,182.6 220.8,184.4 232.0,184.5 243.2,185.8 254.4,187.0 265.5,187.1 276.7,188.4 287.9,190.2 299.1,190.4 310.2,190.9 321.4,192.5 332.6,193.7 343.8,194.7 354.9,194.8 366.1,195.7 377.3,198.0 388.5,198.3 399.6,198.6 410.8,200.0 422.0,200.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,195.4 53.2,196.2 64.4,195.7 75.5,195.3 86.7,193.7 97.9,193.6 109.1,193.9 120.2,194.1 131.4,194.1 142.6,193.3 153.8,193.7 164.9,194.4 176.1,194.4 187.3,195.1 198.5,194.7 209.6,195.6 220.8,196.1 232.0,197.1 243.2,198.0 254.4,197.3 265.5,197.0 276.7,199.5 287.9,200.9 299.1,201.3 310.2,202.6 321.4,203.6 332.6,204.0 343.8,204.4 354.9,205.0 366.1,205.6 377.3,206.4 388.5,206.1 399.6,207.1 410.8,208.2 422.0,208.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,192.9 53.2,195.6 64.4,197.0 75.5,197.0 86.7,198.1 97.9,198.2 109.1,197.4 120.2,198.4 131.4,199.3 142.6,200.7 153.8,201.4 164.9,201.0 176.1,201.6 187.3,201.6 198.5,201.7 209.6,202.1 220.8,202.4 232.0,204.7 243.2,204.6 254.4,204.9 265.5,204.6 276.7,207.0 287.9,207.0 299.1,206.6 310.2,208.2 321.4,208.5 332.6,209.0 343.8,209.6 354.9,210.4 366.1,211.1 377.3,211.6 388.5,211.7 399.6,213.3 410.8,215.0 422.0,215.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,175.2 53.2,173.2 64.4,174.2 75.5,175.2 86.7,176.2 97.9,177.0 109.1,179.0 120.2,178.8 131.4,180.7 142.6,182.1 153.8,182.8 164.9,184.4 176.1,184.8 187.3,187.2 198.5,188.1 209.6,189.8 220.8,190.8 232.0,191.5 243.2,190.4 254.4,190.4 265.5,191.3 276.7,191.8 287.9,191.5 299.1,193.1 310.2,193.2 321.4,195.1 332.6,197.3 343.8,198.0 354.9,198.8 366.1,199.8 377.3,199.4 388.5,199.7 399.6,199.6 410.8,199.9 422.0,201.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">497.4 千克油当量/千美元（2021 年 PPP）</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">11.8 千克油当量/千美元（2021 年 PPP）</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：单位 GDP 能耗：五国（1990—2024）。单位：千克油当量/千美元（2021 年 PPP）；样本：1990—2024 年5国完整年度序列，共 35 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（EG.USE.COMM.GD.PP.KD），见来源[12]；可复算数据表：docs/data-verification/wb-mkt-040-energy-use-per-gdp.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-mkt-040-fossil-electricity-share-6-zh-t wbf-mkt-040-fossil-electricity-share-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-mkt-040-fossil-electricity-share-6-zh-t">化石燃料发电占发电量比重：五国（1990—2024）</title>
<desc id="wbf-mkt-040-fossil-electricity-share-6-zh-d">世界银行化石燃料（石油、天然气与煤炭）发电占发电量比重年度序列，1990—2024 年五国完整年度数据，共 35 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,78.4 53.2,71.5 64.4,68.4 75.5,71.0 86.7,75.8 97.9,78.6 109.1,73.0 120.2,72.6 131.4,74.3 142.6,69.4 153.8,69.4 164.9,77.4 176.1,73.9 187.3,67.4 198.5,71.7 209.6,70.9 220.8,68.1 232.0,66.9 243.2,75.9 254.4,76.0 265.5,79.8 276.7,73.4 287.9,85.0 299.1,86.6 310.2,94.1 321.4,102.3 332.6,107.6 343.8,109.1 354.9,113.8 366.1,119.6 377.3,124.3 388.5,125.6 399.6,130.7 410.8,131.3 422.0,141.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,116.8 53.2,117.9 64.4,115.4 75.5,113.2 86.7,112.9 97.9,118.1 109.1,119.4 120.2,112.2 131.4,109.5 142.6,111.6 153.8,108.4 164.9,106.3 176.1,110.4 187.3,109.4 198.5,109.0 209.6,106.4 220.8,109.1 232.0,106.9 243.2,108.9 254.4,115.6 265.5,112.7 276.7,119.2 287.9,117.5 299.1,121.1 310.2,122.5 321.4,123.8 332.6,130.2 343.8,137.8 354.9,134.9 366.1,138.8 377.3,146.3 388.5,144.7 399.6,147.8 410.8,150.2 422.0,153.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,139.8 53.2,144.4 64.4,141.1 75.5,156.2 86.7,144.3 97.9,155.9 109.1,156.0 120.2,162.2 131.4,166.5 142.6,156.7 153.8,155.9 164.9,156.7 176.1,145.5 187.3,133.1 198.5,143.3 209.6,144.0 220.8,147.0 232.0,127.5 243.2,129.2 254.4,139.3 265.5,136.3 276.7,85.2 287.9,56.7 299.1,57.6 310.2,60.0 321.4,69.5 332.6,76.4 343.8,86.6 354.9,100.4 366.1,105.8 377.3,103.7 388.5,117.1 399.6,118.3 410.8,132.5 422.0,136.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,120.4 53.2,118.9 64.4,129.0 75.5,128.4 86.7,128.7 97.9,130.5 109.1,131.5 120.2,136.1 131.4,131.6 142.6,138.0 153.8,138.2 164.9,139.9 176.1,139.6 187.3,134.3 198.5,140.7 209.6,142.1 220.8,146.6 232.0,140.5 243.2,147.4 254.4,151.0 265.5,151.8 276.7,148.4 287.9,150.9 299.1,152.3 310.2,161.2 321.4,167.4 332.6,163.5 343.8,172.7 354.9,179.1 366.1,198.4 377.3,209.6 388.5,195.1 399.6,189.9 410.8,208.8 422.0,215.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,101.3 53.2,94.0 64.4,87.7 75.5,81.6 86.7,87.4 97.9,74.8 109.1,70.1 120.2,71.4 131.4,74.6 142.6,69.3 153.8,65.0 164.9,64.7 176.1,60.4 187.3,63.5 198.5,66.9 209.6,74.5 220.8,78.8 232.0,78.4 243.2,71.7 254.4,69.5 265.5,74.4 276.7,79.6 287.9,73.7 299.1,78.5 310.2,74.4 321.4,70.2 332.6,72.6 343.8,75.3 354.9,77.9 366.1,86.0 377.3,91.1 388.5,92.6 399.6,94.9 410.8,86.3 422.0,91.6"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">89.3 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">37.3 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：化石燃料发电占发电量比重：五国（1990—2024）。单位：%；样本：1990—2024 年5国完整年度序列，共 35 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（EG.ELC.FOSL.ZS），见来源[13]；可复算数据表：docs/data-verification/wb-mkt-040-fossil-electricity-share.csv。</figcaption>
</figure>

## 判读清单

环境市场的价格还受“履约周期”影响：年度履约、跨期储存和借用规则会改变现货与期货的价差。若允许无限储存，当前配额会被囤积；若禁止借用，短期短缺会放大价格。分析价格时，要把总量、履约时点和储存规则放在一起，不能只看配额数量。


### 决策单：碳配额与边际减排成本、水权与天气风险、监测、履约与市场设计 怎么放进同一张表

这张交易单先写“谁付钱、付给谁、什么时候付”。读《环境容量与专业市场：碳、水与天气如何定价》时，把“碳配额与边际减排成本”“水权与天气风险”“监测、履约与市场设计”分别放进价格、成本和合约三栏。这是概念文，先把定义和边界钉住，不急着找政策结论。

先写碳配额与边际减排成本的报价口径：元/吨、元/桶、百分比还是基点？含税还是不含税，现货还是期货，哪一个交割月？“把相关关系当成因果关系”往往来自报价单位和合约单位不一致；先换算成同一单位，再比较价差。

接着写水权与天气风险与监测、履约与市场设计的关系：原料、运费、加工费、保证金和基差谁先动，最后改变哪一项现金流。链条上每一环都要写时间和地点，不能只写“成本上升”。

MKT-040｜然后把正文交易算例放回同一张表：先抄下报价单位、合约单位、手续费、保证金和交割成本，换算成同一单位后复算一次，再改一个参数看价差是否翻转。纸面价差不等于可执行利润；若交割品级、仓库或时间窗口不匹配，价差再大也可能做不了。

MKT-040｜最后写反证：若基差走阔、交割品级不符、保证金上调或库容不足，碳配额与边际减排成本的优势是否消失？把“不做的条件”写清楚，比只写方向判断更有用。

MKT-040｜再把合约规则放进来。合约乘数、最小变动、涨跌停、交割单位和最后交易日都会改变盈亏；同一品种不同月份的流动性和基差也不同，不能把主力合约的价格直接套到远月。

MKT-040｜如果只能保留一行，就保留监测、履约与市场设计的执行条件：在哪一个价格、哪一个合约、扣除哪些费用后仍然为正。其余解释可以压缩，这一行不能省；它决定这张单子是交易计划，还是行情评论。

MKT-040｜这张单子不是一次性作业。每读到一个新数字，就回到“碳配额与边际减排成本”或“监测、履约与市场设计”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

MKT-040｜存档时把《环境容量与专业市场：碳、水与天气如何定价》的“碳配额与边际减排成本”与“监测、履约与市场设计”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

MKT-040｜来源怎么用：完整出处见文末来源。这条来自International Carbon Action Partnership，只支撑合约规则或成本口径，不构成交易建议。引用时把作者、标题、年份和访问日期写全，别把教学报价当成实时行情。

## 边界算例：监测误差与跨期储存

文中假设配额 100 吨、实际排放 120 吨、减排成本与配额价格均为 20 元/吨。若监测系统低报 10%，报告排放变为 108 吨，缺口从 20 吨缩到 8 吨；若高报 10%，报告排放 132 吨，缺口扩大到 32 吨。真实排放没有变，配额价格却会因 MRV 误差而波动。

| 监测误差 | 报告排放 | 缺口 | 需要的配额或减排 |
| ---: | ---: | ---: | ---: |
| -10% | 108 吨 | 8 吨 | 8 吨 |
| 0 | 120 吨 | 20 吨 | 20 吨 |
| +10% | 132 吨 | 32 吨 | 32 吨 |

跨期规则也会改变当期价格。若允许把下一年 10 吨配额借到今年，当前缺口从 20 吨降到 10 吨，配额价格可能下跌；若允许把今年剩余配额储存到明年，价格又会被预期收紧。借与储不是免费的风险管理，它们把未来稀缺性搬到今天，必须和总量、履约期一起看。

边界是：碳价不是排放量的直接读数，而是“报告排放—配额—减排成本—跨期规则”的共同结果。监测误差、配额分配和借贷规则任一改变，价格都会变。若碳价上涨而排放下降，不能直接说“价格信号有效”；也可能是配额收紧或 MRV 更严格。判断市场是否有效，至少要同时看这三项，而不是只看价格。

## 关联

- 与 **MKT-026 环境、运力与专业市场** 的关系：母文给出模块总框架；本文把「碳、水与天气风险如何被计量、分配和定价」单独拆开，落到可计算的例子和适用条件上。
- 与 **MKT-027 养老产品与账户** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「碳、水与天气风险如何被计量、分配和定价」。
- 与 **MKT-021 房地产与 REITs** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「碳、水与天气风险如何被计量、分配和定价」。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 碳价题：配额 100 吨、排放 120 吨、减排成本 20 元/吨。缺口多少？若配额价格 30 元，企业会减排还是买配额？
2. 产品题：碳市场、水权和天气衍生品各交易什么？请各写一句。
3. 条件题：列出环境市场失效的三项条件，并说明每项如何影响价格。
4. 用本文的框架说明「碳配额与边际减排成本」与「水权与天气风险」之间的因果链，并给出一个可观察指标。
5. 结合《环境容量与专业市场：碳、水与天气如何定价》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. 结合《环境容量与专业市场：碳、水与天气如何定价》：列出至少三项适用边界，并说明其中哪一项最容易被忽略。
7. 结合《环境容量与专业市场：碳、水与天气如何定价》：构造一个反例，使本文的结论不成立；写清反例需要的条件。
8. 结合《环境容量与专业市场：碳、水与天气如何定价》：如果只能保留一项检查，你会保留哪一项？说明它如何防止最严重的误判。
9. **回源核对。** 回到来源[1]《Emissions Trading Worldwide: Status Report 2025》，找出正文关于“碳配额与边际减排成本”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《环境容量与专业市场：碳、水与天气如何定价》中哪一个结论需要重写。
10. **证据分级。** 从《环境容量与专业市场：碳、水与天气如何定价》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
11. **来源复核（高阶）。** 在《环境容量与专业市场：碳、水与天气如何定价》中，核心来源[1]《Emissions Trading Worldwide: Status Report 2025》（ICAP）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：与 MKT-026 环境、运力与专业市场 的关系：母文给出模块总框架；本文把「碳、水与天气风险如何被计量、分配和定价」单独拆开，落到可计算的例子和适用条件上。请结合《环境容量与专业市场：碳、水与天气如何定价》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 ICAP 的《Emissions Trading Worldwide: Status Report 2025》（https://icapcarbonaction.com/system/files/document/250613_icap_sr25_es_en.pdf，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：与 MKT-026 环境、运力与专业市场 的关系：母文给出模块总框架；本文把「碳、水与天气风险如何被计量、分配和定价」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：环境容量（environmental capacity）是生态系统能吸收或承受的排放、取水和天气冲击的上限。 作答时还应写出边界或反例：第一，总量上限明确；第二，排放或取水可监测、可核查；第三，配额分配规则稳定；第四，履约与惩罚有效；第五，市场流动性足够；第六，跨期 borrowing 与 offset 规则清楚。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-040-01"></div>

<div data-photo="PH-MKT-040-02"></div>

<div data-photo="PH-MKT-040-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] ICAP | 用于核对本文关于「环境容量与专业市场」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] World Bank | 用于核对本文关于「环境容量与专业市场」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] CME Group | 用于核对本文关于「环境容量与专业市场」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] OpenStax | 用于核对本文关于「碳配额与边际减排成本」与「水权与天气风险」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Agriculture, forestry, and fishing, value added (annual % growth)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Carbon dioxide (CO2) net fluxes from LULUCF - Other Land (Mt CO2e)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Carbon dioxide (CO2) emissions (total) excluding LULUCF (Mt CO2e)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Carbon dioxide (CO2) emissions excluding LULUCF per capita (t CO2e/capita)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Carbon dioxide (CO2) emissions from Waste (Mt CO2e)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国单位 GDP 能源消耗（2021 年 PPP 不变价），作为环境容量与能耗强度背景；不是碳排放或碳价估计。 |
| [13] 世界银行 | 用于展示五国化石燃料发电占比，作为温室气体排放与能源结构的背景；不含碳价或外部成本估计。 |

## 来源

1. International Carbon Action Partnership, *Emissions Trading Worldwide: Status Report 2025*, ICAP. https://icapcarbonaction.com/system/files/document/250613_icap_sr25_es_en.pdf
2. World Bank, *State and Trends of Carbon Pricing 2025*, World Bank. https://documents.worldbank.org/curated/en/099052726140533053/pdf/P502283-3c932762-c975-44ed-856e-95d37c1e347d.pdf
3. CME Group, *Overview of Weather Markets*, CME Group. https://www.cmegroup.com/education/lessons/overview-of-weather-markets.html
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
7. World Bank. *Agriculture, forestry, and fishing, value added (annual % growth) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NV.AGR.TOTL.KD.ZG>（访问日期：2026-12-19）
8. World Bank. *Carbon dioxide (CO2) net fluxes from LULUCF - Other Land (Mt CO2e) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.CO2.LU.OL.MT.CE.AR5>（访问日期：2026-12-19）
9. World Bank. *Carbon dioxide (CO2) emissions (total) excluding LULUCF (Mt CO2e) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.CO2.MT.CE.AR5>（访问日期：2026-12-19）
10. World Bank. *Carbon dioxide (CO2) emissions excluding LULUCF per capita (t CO2e/capita) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.CO2.PC.CE.AR5>（访问日期：2026-12-19）
11. World Bank. *Carbon dioxide (CO2) emissions from Waste (Mt CO2e) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.CO2.WA.MT.CE.AR5>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator EG.USE.COMM.GD.PP.KD: Energy use (kg of oil equivalent) per $1,000 GDP (constant 2021 PPP)*. World Bank. <https://data.worldbank.org/indicator/EG.USE.COMM.GD.PP.KD>（访问日期：2026-12-21）
13. World Bank. *World Bank Open Data indicator EG.ELC.FOSL.ZS: Electricity production from oil, gas and coal sources (% of total)*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.FOSL.ZS>（访问日期：2026-12-21）
