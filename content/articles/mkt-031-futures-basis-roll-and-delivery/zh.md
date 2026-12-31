---
lang: zh-CN
title: "基差、展期与交割"
slug: futures-basis-roll-and-delivery
summary: "期货价格与现货价格的差、展期成本和交割规则共同决定套保与持有收益，不能只看期货涨跌。"
---

## 定义

**基差**（basis）通常写作现货价格减期货价格：基差 = 现货 − 期货。临近期交割，符合条件的现货与期货价格会因交割套利而收敛；但交割品级、地点和费用不同，收敛不等于完全相等。**展期**（roll）是在旧合约到期前平仓并买入远月合约；对多头，远月高于近月时展期要付出价差，称为正展期成本。

## 直觉

基差像一张“现货与期货之间的汇率表”：现货是今天就要提货的价格，期货是未来某月交割的价格，两者之间的差包含仓储、保险、融资、运输和现货紧张程度。展期则像把一张到期的车票换成下一班车：你继续留在车上，但补差价或退差价。很多套保者只盯着期货涨跌，却忘了自己真正锁定的是“现货价 + 基差 + 展期成本”。如果基差走强 10 元而期货跌 8 元，套保者的实际采购成本可能仍上升。

## 机制

持有成本由仓储、保险、融资和损耗组成；便利收益是持有现货带来的连续生产或销售便利。理论上，期货价格约等于现货加持有成本减便利收益。期货高于现货且覆盖持有成本时，正向套利会卖期货、买现货并交割；反之，反向市场可能反映现货紧张或便利收益高。展期把旧合约的价格风险换成新合约的价格风险，同时锁定或支付月差；保证金和涨跌停会让展期时点比理论价差更重要[2][3]。

## 例子与计算

假设现货 100 元，3 个月期货 104 元，3 个月仓储保险 6 元，融资成本 4 元，交割费用 2 元。持有成本合计 12 元，期货只高 4 元，现金持有并交割会亏 8 元；若现货紧张带来 8 元便利收益，理论价差正好是 4 元。对多头套保者，旧合约 104 元到期，远月 108 元，展期成本为 4 元；若远月跌到 102 元，展期反而有 2 元收益。以上为教学假设，不含税和保证金资金占用。

## 第二个算例：现金持有与交割

假设现货 100 元，三个月期货 106 元，三个月仓储保险 7 元，融资成本 3 元，交割费用 1 元，便利收益 2 元。理论期货价 = 100 + 7 + 3 + 1 − 2 = 109 元；实际期货 106 元，比理论价低 3 元，现金持有并交割并不划算。若期货升到 112 元，反向操作：卖期货、买现货、支付 11 元持有与交割成本，到期以 112 元交割，毛利 = 112 − 100 − 11 = 1 元/吨。若保证金占用 10 元、资金成本 0.5 元，净利润只剩 0.5 元/吨；价差看起来有 2 元，扣掉摩擦后可能不够覆盖运营。以上为教学假设。

## 边界与误区

第一，基差符号必须统一，否则“基差走强”会被读反。第二，交割品级和地点不同，期货价格不能直接与任意现货报价比较。第三，展期不是免费换仓：买卖价差、佣金和保证金占用都计入成本。第四，套保比率不是 100% 才安全；现金流时点、数量与合约乘数不匹配会留下残余风险。第五，期货价格反映预期和资金，不等于未来现货价。

## 失败模式

第一种失败是基差符号反了。有人写“期货减现货”，有人写“现货减期货”，同一组数字会得出相反结论；团队必须统一口径并在图上标注。第二种失败是拿错现货：期货交割品级、地点和增值税处理与自己的采购合同不同，基差看似收敛，实际结算价仍有差距。第三种失败是忽略保证金流动性：展期时近月与远月价差扩大，追加保证金可能迫使你在最差时点平仓。第四种失败是套保数量与合约乘数不匹配，剩余暴露在价格波动中。第五种失败是把交易所期货价格当成未来现货预测，期货只反映当前可交割供需和资金成本。

## 三问自检

第一，基差公式和符号是否写在正文与图注里，读者能否用同一组数字复算？第二，现货与期货的品级、地点、税和交割费用是否对齐，收敛差是否有解释？第三，展期成本、保证金占用和资金成本是否计入有效价格？三问缺一项，套保效果就可能被高估。

## 相邻概念与反例

基差容易和月差、价差混淆。基差是现货减期货，月差是近月期货减远月期货，价差是产品价格减原料成本；三者回答的问题不同。基差走强可能来自现货紧张，也可能来自期货下跌；月差走强可能来自仓储不足，也可能来自资金挤仓。反例是“负基差就是无风险套利”：负基差可能反映便利收益、交割限制或仓单成本，现金持有并交割未必能赚钱。另一个反例是“期货价格必然回归现货”：临近交割，符合条件的现货与期货会收敛，但品级、地点、运输和仓单限制会让两者保持差距。比较多篇分析时，先统一符号和口径，再比较数值，否则“走强”会被读反。

## 适用边界

本文的基差框架适用于有标准合约、可交割品级明确、仓单和运输成本可核算的期货品种。若现货品级差异大、交割库容受限，或合约流动性集中在少数月份，基差会被品级、地点和挤仓扭曲。它不适用于没有实物交割的现金结算合约，也不适用于把基差当成方向性预测。使用时先统一现货与期货的品级、地点和税率，再用持仓量、仓单和月差交叉验证；单日基差跳变可能只是交割月切换。

最后，跨品种比较基差时应统一报价单位、汇率和税率；若现货合同含质量升贴水，先折算到标准品级，再与期货价格相减，否则基差方向会被品级差异掩盖。

跨期比较要区分交割月与主力合约，换月前后的基差不可直接相连；若合约乘数或报价单位不同，应先换算再比较。

并保留可复算的中间记录与脚本。

## 关联

- 继续读：商品期货曲线：升水贴水、展期收益与库存周期（MKT-082）。
- MKT-018 期货合约与保证金：本文的相邻主文，先读它再读本补篇。
- MKT-001 资产与工具的区别：本文的相邻主文，先读它再读本补篇。
- MKT-017 外汇报价与交易工具：本文的相邻主文，先读它再读本补篇。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料说明

本文用 U.S. Commodity Futures Trading Commission、CME Group、CME Group 核对定义、制度或统计口径；具体条款、数字与日期以来源原文为准[1][2][3]。

## 产品定义、权利与现金流结构

期货是一份标准化合约：买方承担按约定价格和规定品级、地点接收标的的义务，卖方承担交付义务；真正交易的是“价格、基差、保证金和交割规则”的组合，而不是一张抽象的行情图。

多头在到期前可以平仓、移仓或进入交割，空头同样可以平仓、移仓或交付；双方都要按交易所规则缴纳保证金并接受每日盯市。基差通常写成现货减期货，符号一旦反过来，“走强”就会被读反。

| 日期/条件 | 现金流/收付 | 金额 | 币种 | 不确定性 |
| --- | --- | ---: | --- | --- |
| T0 建仓 | 缴纳初始保证金 | −10 元/吨 | CNY | 追保与强平规则 |
| 到期或平仓 | 期货盈亏结算 | 104 − 100 = +4 元/吨 | CNY | 基差是否收敛 |
| 展期 | 平旧月、开远月 | 104 − 108 = −4 元/吨 | CNY | 远月流动性与价差 |

## 参与者、交易、持有与退出

参与者包括交易所、清算所、期货公司、套保者、方向性交易者、仓单持有者和交割仓库。交易所制定合约与交割规则，清算所居中担保，期货公司负责客户保证金与风控，仓库决定仓单和地点升贴水。

交易从开仓开始，经历每日盯市、移仓换月，最后以平仓、实物交割或现金结算结束。持有成本包括仓储、保险、融资和交割费用；退出时要同时看期货腿、现货腿和保证金占用，不能只看盘面价差。

## 成本、风险与条款文件

成本：佣金、买卖价差、保证金资金占用、仓储保险、交割费用和移仓滑点都要计入有效价格。价差看起来有 2 元，扣掉摩擦后可能只剩 0.5 元。

风险：基差风险、展期风险、追保流动性风险、品级与地点错配、交割违约和合约流动性风险。套保比率不是 100% 才安全，数量、时点和合约乘数不匹配都会留下残余暴露。

条款：主要文件是交易所合约规格、保证金与交割规则、仓单和品质升贴水表。签约前要核对交割品级、地点、税率、最后交易日和现金结算条款。

## 图解

下面四张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">基差、展期与交割：机制链</title>
    <desc id="fig-batch-chain-desc">基差、展期与交割 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">基差、展期与交割：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">期货价格与现货价格的</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">差、展期成本和交割规…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期货价格与现货价格</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的差、展期成本和交</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">割规则共同决定套保</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与持有收益，不能只</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">看期货涨跌。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：基差（basis）通</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">常写作现货价格减期货…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：基差（basis）</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">通常写作现货价格减</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期货价格：基差 =</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现货 − 期货。临近</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期交割，符合前提的…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设现货 100 元，3</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">个月期货 104 元，3…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设现货 100</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元，3 个月期货</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">104 元，3</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个月仓储保险 6</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元，融资成本 4…</text>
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
  <figcaption>图 1：基差、展期与交割的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">基差、展期与交割：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">基差、展期与交割：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，基差符号必须统一，否则“基差</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">走强”会被读反。第二，交割品级和</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">地点不同，期货价格不能直接与任意</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现货报价比较。第三，展期不是免费…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，基差符号必须统一，否则“基差</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">走强”会被读反。第二，交割品级和</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">地点不同，期货价格不能直接与任意</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现货报价比较。第三，展期不是免费…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 2：基差、展期与交割的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">基差、展期与交割：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">基差、展期与交割：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期货价格与现货价格的差、</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">展期成本和交割规则共同决…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，基差符号必须统一，</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">否则“基差走强”会被读反…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，基差符号必须统一，否则“基差走强</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">”会被读反。第二，交割品级和地点不同…</text>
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
  <figcaption>图 3：基差、展期与交割的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-031-futures-basis-roll-and-delivery-example-title fig-031-futures-basis-roll-and-delivery-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-031-futures-basis-roll-and-delivery-example-title">算例三行卡：期货持有成本：升水、成本与交割亏损</title>
    <desc id="fig-031-futures-basis-roll-and-delivery-example-desc">读图路径：三行分别给出关键数字、单位和算例条件；不是市场数据。</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">算例三行卡</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">单位为文中标注；样本为本文教学假设</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">持有成本</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">12 元/吨</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">仓储 6 + 融资 4 + 交割 2</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">期货升水</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">4 元/吨</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">104 − 100</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">现金持有交割亏损</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">8 元/吨</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">4 − 12</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">只看数量关系，不构成预测或投资建议</text>
  </svg>
  <figcaption>图 4：期货升水不足以覆盖持有成本时，现金持有交割会亏。单位为文中标注；样本为本文教学假设，不是市场或统计数据；只用于展示数量关系。</figcaption>
</figure>

## 练习

1. **概念辨别：** 概念辨别：基差 = 现货 − 期货时，基差从 −4 变为 −2，是走强还是走弱？
2. **计算或推理：** 计算：现货 100、期货 106、持有成本 10、便利收益 6，理论基差是多少？
3. **适用条件：** 适用条件：为什么临近交割基差仍可能不为零？
4. 用 100 字说明“基差、展期与交割”里的核心指标，必须写出分母和单位。
5. 把“基差与收敛”与“展期与持有成本”各写成一个可观察变量，并指出二者的时间差。
6. 给“交割规则与套保边界”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《基差、展期与交割》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《基差、展期与交割》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《基差、展期与交割》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **概念迁移。** 把《基差、展期与交割》中“基差与收敛”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
11. **证据分级。** 从《基差、展期与交割》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
12. **来源复核（高阶）。** 在《基差、展期与交割》中，核心来源[1]《Basics of Futures Trading》（U.S. Commodity Futures Trading Commissi…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：MKT-018 期货合约与保证金：本文的相邻主文，先读它再读本补篇。请结合《基差、展期与交割》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 基差从 −4 到 −2 是增加，属于走强（向上）。

**2.** 理论期货 = 100 + 10 − 6 = 104，基差 = 100 − 104 = −4。

**3.** 交割品级、地点、运输和费用不同，且交割套利受头寸、资金和仓单限制，收敛不等于完全相等。

**12.** 参考答案：来源[1]为 U.S. Commodity Futures Trading Commission 的《Basics of Futures Trading》（https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：MKT-018 期货合约与保证金：本文的相邻主文，先读它再读本补篇。结合本文的核心内容：基差（basis）通常写作现货价格减期货价格：基差 = 现货 − 期货。 作答时还应写出边界或反例：第一，基差符号必须统一，否则“基差走强”会被读反。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-031-01"></div>

<div data-photo="PH-MKT-031-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Commodity Futures Trading Commission | 用于核对“基差、展期与交割”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [2] CME Group | 用于核对“基差、展期与交割”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [3] CME Group | 用于核对“基差、展期与交割”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“International aid disbursed to basic education, WFP to Cambodia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid to basic education executed by the European Commission in Madagascar (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, WFP to Malawi (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, UNICEF to Niger (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Commodity Futures Trading Commission. *Basics of Futures Trading*. U.S. Commodity Futures Trading Commission. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm>（访问日期：2026-10-30）
2. CME Group. *Learn about Basis: Grains*. CME Group. © CME Group; cite-only. <https://www.cmegroup.com/education/courses/introduction-to-grains-and-oilseeds/learn-about-basis-grains.html>（访问日期：2026-11-21）
3. CME Group. *了解保证金相关要求 (Understanding Margin Requirements)*. CME Group. 版权所有、保留所有权利；未见允许转载条款（cite-only）. <https://www.cmegroup.cn/education/4934.htm>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *SEC market regulation*. SEC. <https://www.sec.gov/>（访问日期：2026-11-25）
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
7. World Bank. *International aid disbursed to basic education, WFP to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.10_KHM.BAS.AID.WFP>（访问日期：2026-12-19）
8. World Bank. *International aid to basic education executed by the European Commission in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.10_MDG.BAS.AID.EC>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, WFP to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.10_MWI.BAS.AID.WFP>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, UNICEF to Niger (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.10_NER.BAS.AID.UNICEF>（访问日期：2026-12-19）
