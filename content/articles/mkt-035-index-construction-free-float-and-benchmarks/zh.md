---
lang: zh-CN
title: "指数编制：自由流通与基准选择"
slug: index-construction-free-float-and-benchmarks
summary: "指数不是市场本身，而是一套可复制的筛选、加权、封顶和再平衡规则；基准选择会改变业绩归因。"
---

## 定义

**指数**是按公开规则选出一组证券并按规则加权的统计组合。**自由流通调整**只计入可交易的股份，剔除政府、创始人、战略投资者和受限股，避免把不可交易的市值当成可投资权重。**封顶**限制单一成分或前几大成分的权重；**再平衡**按季度、半年或年度调整成分和权重。价格指数只反映价格，总收益指数把分红再投资，二者不能直接比较。

## 直觉

指数像一份公开的菜谱：选哪些股票、每只放多少、多久换一次，都写在编制方案里。自由流通市值是“市场上真正可交易的股份”，要扣掉创始人、政府、战略股东和长期锁定的持股；用总市值会把不可交易的股份也算进权重，让指数偏向股东集中度高的公司。基准选择则是选一把尺子：如果你的组合限制在某个市场、某类股票，尺子必须覆盖同一范围，否则“跑赢基准”可能只是风格暴露的错觉。

## 机制

编制规则通常分四步：先定合格市场与证券类型，再用自由流通市值和流动性筛选，随后按自由流通市值或等权加权，最后施加单票和行业封顶并定期再平衡。公司行动（拆股、增发、并购、分红）会改变市值和权重，指数供应商按规则调整。规则越透明，复制越容易；但供应商对自由流通、外资持股上限和特殊证券的处理仍有裁量。基准选择决定主动管理者的机会集和归因口径[1][2][3]。

## 例子与计算

假设三家公司总市值 100、50、30 亿元，自由流通比例 40%、80%、100%，则自由流通市值为 40、40、30 亿元，合计 110 亿元，权重为 36.4%、36.4%、27.3%。若单票上限 30%，第一家需从 36.4% 削到 30%，多出的 6.4 个百分点按其余权重再分配，最终约 30%、39.6%、30.4%。若第二家也被封顶，需再迭代。以上为教学假设，不含流动性筛选和缓冲区。

## 第二个算例：总市值与自由流通权重

假设指数只有三只股票：A 价格 10 元、总股本 100 股、自由流通 60%；B 价格 20 元、总股本 50 股、自由流通 80%；C 价格 5 元、总股本 200 股、自由流通 50%。总市值分别为 1,000、1,000、1,000 元，等权为各 1/3；自由流通市值分别为 600、800、500 元，合计 1,900 元，权重为 31.6%、42.1%、26.3%。若 A 上涨 20%，B、C 不变，总市值指数上涨 6.67%；自由流通指数只上涨 600 × 20% / 1,900 = 6.32%。两者差 0.35 个百分点，来自 A 的自由流通比例较低。指数再平衡时，权重变化还会触发交易成本；若 A 的自由流通比例从 60% 升到 70%，权重上升，基金必须买入，但买盘本身可能推高价格。以上为教学假设。

## 边界与误区

第一，指数不是可交易组合：它不计交易成本、税、托管和现金拖累。第二，自由流通比例是估计值，供应商可能调整，历史权重也会变。第三，封顶会导致再平衡时的换手和跟踪误差，不能只看权重上限。第四，价格指数与总收益指数的差距来自分红，不能把价格指数收益当成投资者收益。第五，基准可以被选择，但选择基准不能改变实际风险；应与投资范围和约束匹配。

## 失败模式

第一种失败是把总市值权重当成可投资权重，忽略了锁仓、政府持股和外资持股上限。第二种失败是使用过时的自由流通数据：股东增减持、回购和锁定期到期都会改变权重，指数公司通常按季度或事件调整。第三种失败是忽略公司行为：拆股、合并、分红和增发会改变价格与股本，若指数除数不调整，指数会出现虚假跳变。第四种失败是拿全市场指数评价行业组合：范围和风格不一致，超额收益无法归因。第五种失败是把指数历史回测当成未来收益，成分股和权重由今天的规则回溯构造，存在幸存者与规则漂移偏差。

## 三问自检

第一，指数覆盖的市场、市值段和风格是否与组合一致？第二，权重用的是总市值还是自由流通市值，自由流通口径是否含战略持股和外资上限？第三，再平衡频率、除数调整和交易成本是否计入？三问决定你对比的是“同一把尺子”，还是两把不同刻度的尺子。

## 相邻概念与反例

价格指数容易和总回报指数、全收益指数混淆。价格指数只反映价格变动，不含分红；总回报指数把分红再投资，长期收益更高；全收益指数还可能扣除预扣税。三者不能直接比较收益率。反例是“自由流通比例越高越好”：自由流通比例上升会增加可投资权重，但指数再平衡时基金必须买入，买盘可能推高价格，随后再平衡又可能卖出；对长期投资者，交易成本和税可能抵消“更可投资”的好处。另一个反例是“指数历史就是市场历史”：指数成分和权重由今天的规则回溯构造，退市、重组和规则变化会被幸存者偏差掩盖。比较指数时，先看口径、再版权重、再看再平衡成本。

## 适用边界

本文的指数构建框架适用于有明确选样规则、自由流通定义、再平衡频率和加权方式的股票或债券指数。若指数由供应商回填、成分频繁调整，或自由流通比例含战略持股判断，历史可比性会下降。它不适用于把价格指数当总回报，也不适用于忽略再平衡和税的成本比较。使用时先读方法论、再版权重和再平衡日，再用总回报与价格指数交叉核对；指数点位不是可直接复制的组合收益。

最后，跨指数比较应统一货币、分红处理和再平衡时点，否则收益差可能来自口径而非市场。

并披露指数供应商与版本。

并保留可复算的中间记录与脚本。

## 关联

- MKT-005 指数与投资基准：本文的相邻主文，先读它再读本补篇。
- MKT-006 基金的基本结构：本文的相邻主文，先读它再读本补篇。
- MKT-007 ETF 的申赎与折溢价：本文的相邻主文，先读它再读本补篇。
- INV-002 收益风险与成本的取舍：本文的相邻主文，先读它再读本补篇。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料说明

本文用 MSCI、Nasdaq、Investor.gov 核对定义、制度或统计口径；具体条款、数字与日期以来源原文为准[1][2][3]。

## 产品定义、权利与现金流结构

指数是一套按公开规则把一组证券合成一个数字的基准：它规定样本空间、纳入条件、权重方法、再平衡频率和公司行动处理。自由流通市值加权只计入可在市场交易的股份，不把锁定股份当成可投资供给。

指数本身不是可交易资产，而是一套计算规则和许可；投资者通过指数基金、ETF、期货或互换获得暴露。指数提供方拥有方法和商标，基金获得许可后复制或抽样跟踪。

| 日期/条件 | 现金流/收付 | 金额 | 币种 | 不确定性 |
| --- | --- | ---: | --- | --- |
| 基期 | 设定基点与样本 | 100 点 | 指数点 | 样本选择与回溯偏差 |
| 期间 | 分红与价格变动 | 价格指数不含分红 | 指数点 | 总回报与价格回报口径 |
| 再平衡 | 调整成分与权重 | 权重变化 | 指数点 | 换手与市场影响 |

## 参与者、交易、持有与退出

参与者包括指数提供方、交易所、ETF 发行人、做市商、托管行、数据供应商和投资者。指数提供方维护方法，ETF 发行人创建份额，做市商提供二级流动性，托管行持有资产。

指数暴露可以通过 ETF 申购赎回、期货、期权、互换或直接复制组合获得。持有期要处理再平衡、公司行动、分红和跟踪误差；退出时要区分卖出 ETF、赎回份额和平仓衍生品。

## 成本、风险与条款文件

成本：管理费、申赎费、买卖价差、跟踪误差、再平衡交易成本、许可费和税。低费率不等于低总成本，抽样复制和流动性差的成分会放大偏差。

风险：跟踪误差、再平衡风险、集中度风险、流动性风险、方法变更风险、许可终止风险和基准操纵风险。自由流通调整不完美，数据延迟和外资持股限制也会影响可投资权重。

条款：主要文件是指数方法手册、许可协议、ETF 招募说明书、再平衡公告和数据许可条款。要核对样本空间、自由流通因子、权重上限、缓冲区和公司行动规则。

## 图解

下面四张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">指数编制：自由流通与基准选择：机制链</title>
    <desc id="fig-batch-chain-desc">指数编制：自由流通与基准选择 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">指数编制：自由流通与基准选择：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">指数不是市场本身，而</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">是一套可复制的筛选、…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数不是市场本身，</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">而是一套可复制的筛</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">选、加权、封顶和再</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">平衡规则；基准选择</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">会改变业绩归因。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：指数是按公开规</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">则选出一组证券并按规…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：指数是按公开</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">规则选出一组证券并</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">按规则加权的统计组</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">合。自由流通调整只</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">计入可交易的股份…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设三家公司总市值</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">100、50、30…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设三家公司总市值</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 100、50、30</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">亿元，自由流通比例</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 40%、80%、100%，</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">则自由流通市值为…</text>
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
  <figcaption>图 1：指数编制：自由流通与基准选择的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">指数编制：自由流通与基准选择：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">指数编制：自由流通与基准选择：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，指数不是可交易组合：它不计</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">交易成本、税、托管和现金拖累。第</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">二，自由流通比例是估计值，供应商</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可能调整，历史权重也会变。第三…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，指数不是可交易组合：它不计</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">交易成本、税、托管和现金拖累。第</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">二，自由流通比例是估计值，供应商</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可能调整，历史权重也会变。第三…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 2：指数编制：自由流通与基准选择的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">指数编制：自由流通与基准选择：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">指数编制：自由流通与基准选择：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数不是市场本身，而是一</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">套可复制的筛选、加权、封…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，指数不是可交易组合</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">：它不计交易成本、税、托…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，指数不是可交易组合：它不计交易</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">成本、税、托管和现金拖累。第二，自由…</text>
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
  <figcaption>图 3：指数编制：自由流通与基准选择的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-035-index-construction-free-float-and-benchmarks-example-title fig-035-index-construction-free-float-and-benchmarks-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-035-index-construction-free-float-and-benchmarks-example-title">算例三行卡：指数权重：自由流通市值与单票上限</title>
    <desc id="fig-035-index-construction-free-float-and-benchmarks-example-desc">读图路径：三行分别给出关键数字、单位和算例条件；不是市场数据。</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">算例三行卡</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">单位为文中标注；样本为本文教学假设</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">自由流通市值合计</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">1,900 元</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">600 + 800 + 500</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">A 权重</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">31.6%</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">600 / 1,900</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">B 权重</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">42.1%</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">800 / 1,900</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">只看数量关系，不构成预测或投资建议</text>
  </svg>
  <figcaption>图 4：自由流通比例会改变权重，总市值不是唯一口径。单位为文中标注；样本为本文教学假设，不是市场或统计数据；只用于展示数量关系。</figcaption>
</figure>

## 练习

1. **概念辨别：** 概念辨别：为什么自由流通市值加权比总市值加权更接近可投资组合？
2. **计算或推理：** 计算：自由流通市值 40、40、30，合计 110，三家公司权重各是多少？
3. **适用条件：** 适用条件：指数基金跟踪指数时，哪些成本会造成跟踪差异？
4. 用 100 字说明“指数编制：自由流通与基准选择”里的核心指标，必须写出分母和单位。
5. 把“纳入与自由流通”与“加权、封顶与再平衡”各写成一个可观察变量，并指出二者的时间差。
6. 给“基准、跟踪与归因”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《指数编制：自由流通与基准选择》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《指数编制：自由流通与基准选择》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《指数编制：自由流通与基准选择》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **回源核对。** 回到来源[1]《MSCI Global Investable Market Indexes Methodology (October 2026)》，找出正文关于“纳入与自由流通”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《指数编制：自由流通与基准选择》中哪一个结论需要重写。
11. **证据分级。** 从《指数编制：自由流通与基准选择》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
12. **来源复核（高阶）。** 在《指数编制：自由流通与基准选择》中，核心来源[1]《MSCI Global Investable Market Indexes Methodology (October 2026)》（MSCI）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：MKT-005 指数与投资基准：本文的相邻主文，先读它再读本补篇。请结合《指数编制：自由流通与基准选择》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 总市值包含不可交易股份，按总市值加权会把无法买入的权重分配给投资者；自由流通只计可交易部分。

**2.** 40/110=36.36%，40/110=36.36%，30/110=27.27%。

**3.** 管理费、交易佣金、买卖价差、税、现金拖累、抽样复制和再平衡换手都会造成跟踪差异。

**12.** 参考答案：来源[1]为 MSCI 的《MSCI Global Investable Market Indexes Methodology (October 2026)》（https://www.msci.com/index/methodology/latest/GIMI，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：MKT-005 指数与投资基准：本文的相邻主文，先读它再读本补篇。结合本文的核心内容：指数是按公开规则选出一组证券并按规则加权的统计组合。 作答时还应写出边界或反例：第一，指数不是可交易组合：它不计交易成本、税、托管和现金拖累。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-035-01"></div>

<div data-photo="PH-MKT-035-02"></div>

<div data-photo="PH-MKT-035-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] MSCI | 用于核对“指数编制：自由流通与基准选择”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [2] Nasdaq | 用于核对“指数编制：自由流通与基准选择”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [3] Investor.gov | 用于核对“指数编制：自由流通与基准选择”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“B-READY: Utility Services Pillar 2: Quality of Governance and Transparency of Utility Services”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to basic education, Netherlands to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, Sida to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, UNICEF to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to basic education, USAID to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. MSCI. *MSCI Global Investable Market Indexes Methodology (October 2026)*. MSCI. Copyrighted; all rights reserved, site terms apply (cite-only). <https://www.msci.com/index/methodology/latest/GIMI>（访问日期：2026-10-30）
2. Nasdaq. *Nasdaq-100 Index Methodology*. Nasdaq. Nasdaq methodology PDF: copyright reserved, no reuse grant. <https://indexes.nasdaqomx.com/docs/Methodology_NDX.pdf>（访问日期：2026-11-05）
3. U.S. Securities and Exchange Commission, Investor.gov. *Index Funds*. Investor.gov. FINRA-operated site for the SEC; © FINRA — cite and link only, no reproduction. <https://www.investor.gov/introduction-investing/investing-basics/investment-products/mutual-funds-and-exchange-traded-4>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *SEC market regulation*. SEC. <https://www.sec.gov/>（访问日期：2026-11-25）
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
7. World Bank. *B-READY: Utility Services Pillar 2: Quality of Governance and Transparency of Utility Services — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.US.P2>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to basic education, Netherlands to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.13_ETH.BAS.AID.NLD>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, Sida to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.14_ETH.BAS.AID.SIDA>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, UNICEF to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.15_ETH.BAS.AID.UNICEF>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to basic education, USAID to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.16_ETH.BAS.AID.USAID>（访问日期：2026-12-19）
