---
lang: zh-CN
title: 长寿风险与年金：把积蓄换成终身现金流
slug: longevity-annuity-payout-inflation-fees
summary: 年金的核心不是“收益高不高”，而是把不确定的寿命换成确定的现金流。它用生存者分摊死亡率风险，但也把通胀、费用和对手方风险转移给投保人。
---


## 定义与直觉

**长寿风险**指个人寿命超过储蓄所能支撑年限的风险。**年金**是把一笔本金交给保险公司，换取终身或固定期限的现金流；**年金化**是把储蓄转为年金的过程。

年金的核心机制是**死亡率 pooling**：活得久的人领取的时间长，早逝的人领取的时间短，保险公司用生存者分摊风险。对个人来说，年金把“我可能活到 95 岁但钱不够”变成“每年固定领取，直到去世”。

年金不是没有代价：固定年金不抗通胀，变额年金有市场风险，指数年金有上限和参与率，所有年金都有费用和对手方风险。买年金是买保险，不是买高收益[1][2]。

## 正式表达与示例

假设 60 岁投保，一次性缴 100 万元，预定利率 3%，预期余命 25 年，忽略费用。用年金现值公式粗算年付额：`PMT = PV × r / [1 − (1+r)^(−n)]`，即 `100×0.03/[1−1.03^(−25)] ≈ 5.7 万元`。

若费用率 1%，实际年付额降到约 5.4 万元；若选择 2% 通胀调整，首年支付更低（约 4.3 万元），但每年递增。若活到 95 岁，固定年金的总领取约 200 万元；若只活到 75 岁，总领取约 86 万元。

年金的价值在于“活得久”的保险，不在于“平均寿命”的算术；用平均余命判断年金划不划算，会忽略尾部风险。以上数字均为教学假设。

## 三个权衡

**权衡一：固定 vs 通胀调整。** 固定年金前期支付高，但购买力被通胀侵蚀；通胀调整年金前期低，长期购买力更稳。

**权衡二：终身 vs 固定期限。** 终身年金保险长寿风险，但遗产少；固定期限年金保留遗产可能，但不保长寿。

**权衡三：费用与对手方。** 年金费用包括管理费、 mortality 费、附加 rider 费和退保费；保险公司破产风险由州担保协会或监管兜底，但额度有限。

选择年金要看现金流缺口、其他收入（社保、租金）和风险承受力，而不是单看年化收益率[3][4]。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-longevity-annuity-payout-inflation-fees-1-title fig-longevity-annuity-payout-inflation-fees-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-longevity-annuity-payout-inflation-fees-1-title">把储蓄换成终身现金流</title>
<desc id="fig-longevity-annuity-payout-inflation-fees-1-desc">四步：本金、年金化、终身现金流、长寿风险。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">年金化的传导链</text>
<text x="24" y="54" font-size="11" text-anchor="start">本金、年金化、终身现金流、长寿风险四步。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">本金</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">100 万</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">年金化</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">投保</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">终身现金流</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">5.7 万/年</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">长寿风险</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">转移</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：把储蓄换成终身现金流；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-longevity-annuity-payout-inflation-fees-2-title fig-longevity-annuity-payout-inflation-fees-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-longevity-annuity-payout-inflation-fees-2-title">固定、含费与通胀调整</title>
<desc id="fig-longevity-annuity-payout-inflation-fees-2-desc">三种方案的年付额对比。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">三种年金年付额</text>
<text x="24" y="54" font-size="11" text-anchor="start">固定 5.7 万元；含 1% 费用 5.4 万元；2% 通胀调整首年</text>
<text x="24" y="68" font-size="11" text-anchor="start"> 4.3 万元。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">固定</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">5.7</text>
<text x="20" y="145" font-size="12">含费</text>
<rect x="178" y="126" width="341.0526315789474" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">5.4</text>
<text x="20" y="193" font-size="12">通胀调整</text>
<rect x="178" y="174" width="271.57894736842104" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">4.3</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：万元/年。</text>
</g>
</svg>
<figcaption>图 2：固定、含费与通胀调整；教学假设。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-longevity-annuity-payout-inflation-fees-3-title fig-longevity-annuity-payout-inflation-fees-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-longevity-annuity-payout-inflation-fees-3-title">退休充足度的二维矩阵</title>
<desc id="fig-longevity-annuity-payout-inflation-fees-3-desc">两轴：寿命长短、储蓄高低；四象限对应充足、需年金、遗产型和缺口。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">寿命与储蓄的四类退休状态</text>
<text x="24" y="54" font-size="11" text-anchor="start">寿命长、储蓄足最稳；寿命长、储蓄不足需要年金或延迟退休。</text>
<text x="40" y="68" font-size="11">寿命长</text>
<text x="40" y="286" font-size="11">寿命短</text>
<text x="110" y="314" font-size="11" text-anchor="middle">储蓄低</text>
<text x="500" y="314" font-size="11" text-anchor="middle">储蓄高</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">缺口</text>
<text x="108" y="130" font-size="11" text-anchor="start">寿命长、储蓄低</text>
<text x="108" y="170" font-size="11" font-weight="700">年金/延迟</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">充足</text>
<text x="350" y="130" font-size="11" text-anchor="start">寿命长、储蓄高</text>
<text x="350" y="170" font-size="11" font-weight="700">稳健</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">遗产型</text>
<text x="108" y="244" font-size="11" text-anchor="start">寿命短、储蓄高</text>
<text x="108" y="284" font-size="11" font-weight="700">可传承</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">基本</text>
<text x="350" y="244" font-size="11" text-anchor="start">寿命短、储蓄低</text>
<text x="350" y="284" font-size="11" font-weight="700">靠社保</text>
</g>
</svg>
<figcaption>图 3：退休充足度的二维矩阵；对比分类示意。</figcaption>
</figure>

图 1 把本金、年金化、终身现金流和长寿风险串成一条链；图 2 比较固定、通胀调整和含费用三种年付额；图 3 用“寿命—储蓄”两轴划出四类退休状态。图中数字均为教学假设。

## 适用条件、边界与常见误区

**边界一：年金不是投资替代品。** 年金的核心是保险和现金流，不是资本增值；把年金当高收益产品会失望。

**边界二：死亡率改善会推高成本。** 人均寿命延长，年金成本上升，保险公司会调整定价；今天的报价不保证未来同样便宜。

**边界三：税收与遗产规则。** 年金领取可能按普通收入纳税，遗产安排受限；要结合税务和继承规划。

**误解一：年金一定不划算。** 对长寿概率高、现金流缺口大的人，年金提供保险价值；对寿命预期短、遗产需求高的人，可能不适合。

**误解二：变额年金等于基金。** 变额年金含保险成分、费用和 rider，风险收益特征与直接买基金不同。

## 深化：年金给付的算例与敏感性

**年金给付的起点是“资金池+死亡率”**。假设 65 岁人群用 10 万元购买即期年金，保险公司按 3% 的年金因子给付，每年约 3,000 元；若按 5% 给付，每年 5,000 元。给付率越高，要么假设死亡率更高、利率更高，要么费用更低，要么保险公司承担更大风险。没有免费的午餐。

**货币价值（money's worth）** 是比较年金好坏的核心指标：预期给付的现值除以保费。若预期给付现值只有保费的 85%，说明 15% 被费用、利润和逆向选择吃掉；若接近 100%，对长寿者更有利。计算需要死亡率表、折现率和费用假设，不同假设会给出不同结论。

**通胀调整**会显著降低初始给付。完全指数化的年金，初始给付通常比固定年金低 25%—35%；因为保险公司要预留通胀补偿。若通胀长期高于假设，固定年金的购买力会快速下降；若通胀低于假设，指数化年金显得“买贵了”。选择取决于是否有其他通胀对冲资产。

**费用敏感性**：管理费从 0.5% 升到 1.5%，在 20 年给付期里可能吃掉 10% 以上的现值；前端销售费、退保费和保险合同附加费也要计入。比较年金时，要看“扣除全部费用后的给付率”，而不是宣传的毛给付率。

**长寿风险的分担**是年金相对个人储蓄的最大优势。个人不知道自己活多久，年金池把长寿者和短寿者的资金再分配，产生“死亡率红利”；但这也意味着年金的收益高度依赖池子的年龄结构和逆向选择。

**递延年金**是另一种设计：65 岁不开始领，等到 80 或 85 岁才开始，给付可以高很多，因为保险公司只对存活者支付。它适合作为“长寿保险”，而不是全部退休收入的替代。

**与自主提取比较**：自主提取面临顺序风险和长寿风险，可能提前耗尽；年金提供终身收入，但流动性差、遗产价值低。常见做法是“社会保障+部分年金覆盖必需支出+投资组合覆盖弹性支出”，而不是全部年金化。

**保险公司风险**：年金是长期负债，保险公司需要匹配久期和利率；若准备金不足或投资失败，给付可能受影响。监管偿付能力、州担保基金和合同条款都要看。

**最后**，年金不是“划不划算”的单一算术题，而是“用流动性换终身保障”的保险决策。先算必需支出缺口，再比较给付率、通胀保护和费用，最后决定是否部分年金化。

## 决策清单：买多少、买哪种

**先算必需支出缺口**：把社会保障、养老金、租金收入等稳定现金流加总，减去基本生活、医疗和照护支出；缺口为正，才需要考虑年金。缺口为负，年金不是必需。

**再分两层覆盖**：第一层用即期或递延年金覆盖“无论如何都要花”的支出；第二层用投资组合覆盖旅行、礼物等弹性支出。不要把所有储蓄年金化，否则失去应对医疗和意外的流动性。

**比较三种设计**：固定年金给付高、通胀风险自担；指数年金初始给付低、购买力稳定；递延年金把给付集中到高龄，适合作为长寿保险。三种可以组合，不必二选一。

**看四个数字**：扣除全部费用后的给付率、货币价值、保险公司偿付能力、合同的通胀和遗属条款。给付率高的产品可能费用低，也可能假设激进；货币价值低说明费用或逆向选择重。

**压力测试**：活到 95 岁、通胀 4%、费用上升、保险公司评级下调，分别看收入是否够。若压力下缺口仍大，增加年金或推迟领取；若压力下仍有富余，减少年金、保留流动性。

**边界**：年金解决长寿风险，不解决通胀风险、医疗风险和保险公司信用风险；它也不是遗产规划工具。先明确目标，再选产品。

## 年金配置清单

比较“买多少年金、买哪种、什么时候买”，先核对五项：

1. **给付是名义还是通胀挂钩？** 名义年金在通胀期购买力下降；通胀挂钩年金保费更高，但更匹配长寿支出。
2. **费用是前置还是逐年扣除？** 佣金、管理费和退保费用会显著改变有效收益率；要把所有费用折成同一口径。
3. **长寿风险由谁承担？** 年金把个体长寿风险交给保险公司；但保险公司破产、监管兜底和再保险安排仍要查。
4. **流动性代价能否承受？** 年金通常不可逆；要保留应急资金和医疗支出，避免把全部储蓄年金化。
5. **税档和领取顺序如何互动？** 递延税、RMD、社保和年金领取时间会改变终身税负；先算现金流，再算税率。

年金的优势是把不确定的长寿变成可预算的收入；劣势是失去灵活性和部分遗产。配置比例取决于支出缺口、资产规模和风险承受力，而不是单一收益率比较。

## 反证条件

年金配置的结论依赖长寿、费用和通胀：

1. **高通胀持续。** 若名义年金在高通胀期购买力快速下降，通胀挂钩产品或部分配置更有价值。
2. **费用高于预期。** 若佣金和管理费侵蚀收益，年金化的盈亏平衡年龄上升。
3. **保险公司信用风险。** 若承保人资本不足或监管兜底有限，年金承诺的信用折价要计入。
4. **流动性需求上升。** 若医疗或照护支出超预期，过度年金化会限制应对能力。

**实践含义：** 年金化的比例应由支出缺口、长寿风险和流动性缓冲共同决定；把年金当收益产品比较，会忽略保险价值。

**数据附注：** 比较年金时用同一生命表和同一费用口径；不同承保人的死亡率假设不同。

<figure>
  <svg role="img" aria-labelledby="fin-047-zh-fig4-title fin-047-zh-fig4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fin-047-zh-fig4-title">边界条件判断卡</title>
    <desc id="fin-047-zh-fig4-desc">四个条件分别检查长寿风险、年金化、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。</desc>
    <rect x="14" y="8" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="12" font-weight="700" fill="var(--text)">四项条件至少三项成立，才外推</text>
  <rect x="14" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 1</text>
    <foreignObject x="24" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">长寿风险</div></foreignObject>
  <rect x="244" y="54" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="74" font-size="10" font-weight="700" fill="var(--accent)">条件 2</text>
    <foreignObject x="254" y="82" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">年金化</div></foreignObject>
  <rect x="14" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 3</text>
    <foreignObject x="24" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">数据口径一致</div></foreignObject>
  <rect x="244" y="174" width="202" height="88" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="194" font-size="10" font-weight="700" fill="var(--accent)">条件 4</text>
    <foreignObject x="254" y="202" width="182" height="50"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 12px/1.35 inherit; color: var(--text);">时间窗口足够</div></foreignObject>
  </svg>
  <figcaption>图 4：边界条件判断卡。 四个条件分别检查长寿风险、年金化、数据口径一致、时间窗口足够；四项中至少三项成立，才把本文结论外推到新场景。 教学判断图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-047-life-expectancy-5-zh-t wbf-fin-047-life-expectancy-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-047-life-expectancy-5-zh-t">出生时预期寿命：五国（1960—2024）</title>
<desc id="wbf-fin-047-life-expectancy-5-zh-d">世界银行出生时预期寿命（岁），1960—2024 年五国完整年度序列，共 65 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 47.9,194.4 53.9,160.9 59.8,158.7 65.8,156.6 71.7,154.6 77.6,152.5 83.6,150.2 89.5,147.8 95.4,145.3 101.4,142.7 107.3,139.9 113.3,137.3 119.2,134.4 125.1,132.1 131.1,129.9 137.0,129.1 142.9,125.2 148.9,123.2 154.8,121.4 160.8,119.7 166.7,118.0 172.6,116.6 178.6,115.1 184.5,113.8 190.4,112.6 196.4,111.5 202.3,110.3 208.3,109.3 214.2,108.3 220.1,107.6 226.1,106.2 232.0,104.8 237.9,103.4 243.9,102.4 249.8,100.7 255.8,99.3 261.7,98.0 267.6,96.9 273.6,95.8 279.5,94.8 285.4,93.6 291.4,92.4 297.3,91.4 303.3,90.3 309.2,89.2 315.1,88.2 321.1,87.0 327.0,86.9 332.9,85.4 338.9,84.3 344.8,83.6 350.8,82.6 356.7,81.8 362.6,81.0 368.6,80.2 374.5,79.5 380.4,79.4 386.4,77.9 392.3,77.2 398.3,77.0 404.2,76.7 410.1,76.4 416.1,77.2 422.0,77.0"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,102.6 47.9,101.0 53.9,101.5 59.8,102.1 65.8,101.3 71.7,101.2 77.6,101.2 83.6,100.1 89.5,102.0 95.4,100.3 101.4,99.3 107.3,98.4 113.3,98.3 119.2,97.6 125.1,95.8 131.1,93.8 137.0,93.0 142.9,91.8 148.9,91.4 154.8,90.0 160.8,90.7 166.7,89.4 172.6,88.3 178.6,88.0 184.5,87.7 190.4,87.7 196.4,87.5 202.3,87.1 208.3,87.1 214.2,86.3 220.1,85.7 226.1,85.2 232.0,84.4 237.9,85.0 243.9,84.4 249.8,84.4 255.8,83.2 261.7,81.9 267.6,81.4 273.6,81.4 279.5,81.3 285.4,80.6 291.4,80.3 297.3,80.0 303.3,78.6 309.2,78.6 315.1,78.0 321.1,77.1 327.0,76.9 332.9,75.8 338.9,75.4 344.8,75.0 350.8,74.7 356.7,74.7 362.6,74.4 368.6,74.9 374.5,75.4 380.4,75.4 386.4,75.1 392.3,74.6 398.3,80.2 404.2,82.2 410.1,78.8 416.1,75.8 422.0,74.3"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,109.0 47.9,107.0 53.9,106.1 59.8,102.7 65.8,101.2 71.7,101.0 77.6,99.0 83.6,97.3 89.5,96.9 95.4,96.1 101.4,95.9 107.3,93.1 113.3,92.1 119.2,91.6 125.1,90.5 131.1,88.7 137.0,87.3 142.9,85.5 148.9,84.5 154.8,82.9 160.8,83.3 166.7,82.0 172.6,80.5 178.6,80.4 184.5,79.2 190.4,78.4 196.4,77.0 202.3,75.7 208.3,76.0 214.2,74.7 220.1,74.4 226.1,73.8 232.0,73.7 237.9,73.0 243.9,71.8 249.8,72.3 255.8,70.2 261.7,69.5 267.6,69.3 273.6,69.4 279.5,67.5 285.4,66.4 291.4,65.6 297.3,65.4 303.3,64.5 309.2,64.8 315.1,63.6 321.1,63.1 327.0,62.8 332.9,61.7 338.9,62.0 344.8,62.8 350.8,61.2 356.7,60.5 362.6,59.7 368.6,59.1 374.5,58.5 380.4,58.1 386.4,57.8 392.3,57.3 398.3,56.7 404.2,57.0 410.1,58.4 416.1,58.3 422.0,58.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,104.8 47.9,103.0 53.9,102.5 59.8,102.1 65.8,100.5 71.7,100.6 77.6,100.2 83.6,99.6 89.5,100.7 95.4,101.1 101.4,100.5 107.3,99.7 113.3,99.0 119.2,98.4 125.1,97.4 131.1,97.9 137.0,96.5 142.9,94.7 148.9,94.7 154.8,93.7 160.8,93.2 166.7,92.4 172.6,91.5 178.6,90.6 184.5,89.2 190.4,88.9 196.4,88.2 202.3,86.9 208.3,86.3 214.2,85.7 220.1,86.1 226.1,85.3 232.0,83.8 237.9,83.6 243.9,82.4 249.8,81.9 255.8,81.2 261.7,79.9 267.6,78.7 273.6,77.9 279.5,77.3 285.4,76.0 291.4,76.3 297.3,75.9 303.3,74.9 309.2,74.1 315.1,73.5 321.1,72.3 327.0,71.6 332.9,71.3 338.9,70.9 344.8,69.5 350.8,69.2 356.7,69.3 362.6,67.5 368.6,68.8 374.5,67.8 380.4,67.8 386.4,68.1 392.3,66.8 398.3,67.6 404.2,68.4 410.1,68.9 416.1,67.6 422.0,68.4"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,177.5 47.9,176.8 53.9,175.9 59.8,174.9 65.8,174.0 71.7,177.7 77.6,176.6 83.6,175.7 89.5,170.3 95.4,169.3 101.4,168.3 107.3,167.3 113.3,166.3 119.2,165.0 125.1,163.1 131.1,161.5 137.0,159.8 142.9,158.2 148.9,156.4 154.8,154.5 160.8,152.7 166.7,150.9 172.6,149.2 178.6,147.5 184.5,145.9 190.4,144.3 196.4,142.7 202.3,141.3 208.3,139.9 214.2,138.5 220.1,137.2 226.1,135.9 232.0,134.6 237.9,133.4 243.9,132.1 249.8,130.9 255.8,129.7 261.7,128.4 267.6,127.1 273.6,125.8 279.5,124.3 285.4,123.1 291.4,121.5 297.3,120.2 303.3,119.0 309.2,117.5 315.1,116.2 321.1,114.9 327.0,113.5 332.9,112.1 338.9,110.7 344.8,109.2 350.8,107.8 356.7,106.5 362.6,105.2 368.6,103.9 374.5,102.8 380.4,101.6 386.4,100.6 392.3,99.5 398.3,101.4 404.2,110.3 410.1,96.6 416.1,95.6 422.0,94.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">88.7 岁</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">29.3 岁</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：出生时预期寿命：五国（1960—2024）。单位：岁；样本：1960—2024 年5国完整年度序列，共 65 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SP.DYN.LE00.IN），见来源[12]；可复算数据表：docs/data-verification/wb-fin-047-life-expectancy.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-047-life-expectancy-female-6-zh-t wbf-fin-047-life-expectancy-female-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-047-life-expectancy-female-6-zh-t">女性出生时预期寿命：五国（1960—2024）</title>
<desc id="wbf-fin-047-life-expectancy-female-6-zh-d">世界银行女性出生时预期寿命（岁），1960—2024 年五国完整年度序列，共 65 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 47.9,194.2 53.9,160.3 59.8,158.3 65.8,156.3 71.7,154.2 77.6,152.4 83.6,150.4 89.5,148.2 95.4,145.9 101.4,143.5 107.3,141.0 113.3,138.4 119.2,135.4 125.1,132.8 131.1,130.5 137.0,130.0 142.9,125.8 148.9,123.9 154.8,122.0 160.8,120.3 166.7,118.6 172.6,117.1 178.6,115.6 184.5,114.3 190.4,113.1 196.4,111.9 202.3,110.6 208.3,109.5 214.2,108.6 220.1,108.2 226.1,106.7 232.0,105.4 237.9,103.8 243.9,102.6 249.8,100.8 255.8,99.4 261.7,98.2 267.6,97.1 273.6,96.2 279.5,95.2 285.4,94.0 291.4,92.9 297.3,91.8 303.3,90.7 309.2,89.5 315.1,88.5 321.1,87.5 327.0,87.3 332.9,85.7 338.9,84.8 344.8,83.9 350.8,82.9 356.7,82.2 362.6,81.3 368.6,80.5 374.5,79.7 380.4,79.0 386.4,78.1 392.3,77.6 398.3,76.8 404.2,77.1 410.1,76.4 416.1,77.0 422.0,76.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,100.5 47.9,99.0 53.9,99.3 59.8,99.6 65.8,98.7 71.7,98.4 77.6,98.1 83.6,96.9 89.5,97.5 95.4,96.6 101.4,95.7 107.3,94.8 113.3,94.5 119.2,93.9 125.1,92.1 131.1,90.0 137.0,89.4 142.9,88.2 148.9,87.9 154.8,86.4 160.8,87.6 166.7,86.4 172.6,85.5 178.6,85.5 184.5,85.2 190.4,85.2 196.4,85.2 202.3,84.9 208.3,84.9 214.2,84.3 220.1,83.4 226.1,83.1 232.0,82.5 237.9,83.4 243.9,82.8 249.8,83.1 255.8,82.5 261.7,81.6 267.6,81.3 273.6,81.6 279.5,81.9 285.4,81.3 291.4,81.0 297.3,80.7 303.3,79.5 309.2,79.5 315.1,78.9 321.1,78.0 327.0,78.0 332.9,77.1 338.9,76.8 344.8,76.5 350.8,76.2 356.7,76.2 362.6,75.9 368.6,76.2 374.5,76.5 380.4,76.5 386.4,76.2 392.3,75.6 398.3,80.1 404.2,81.9 410.1,79.2 416.1,76.5 422.0,75.6"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,109.3 47.9,107.5 53.9,106.4 59.8,102.8 65.8,101.2 71.7,101.1 77.6,99.0 83.6,97.4 89.5,96.9 95.4,95.8 101.4,95.9 107.3,93.1 113.3,92.0 119.2,91.8 125.1,90.9 131.1,89.2 137.0,87.8 142.9,86.0 148.9,84.8 154.8,83.2 160.8,83.6 166.7,82.4 172.6,80.8 178.6,80.5 184.5,79.3 190.4,78.4 196.4,77.0 202.3,75.7 208.3,75.9 214.2,74.5 220.1,74.1 226.1,73.5 232.0,73.2 237.9,72.3 243.9,70.9 249.8,71.3 255.8,69.1 261.7,68.4 267.6,67.8 273.6,67.9 279.5,66.0 285.4,65.0 291.4,64.1 297.3,63.8 303.3,63.1 309.2,63.3 315.1,62.4 321.1,61.9 327.0,61.7 332.9,60.5 338.9,60.9 344.8,62.1 350.8,60.6 356.7,60.0 362.6,59.3 368.6,58.9 374.5,58.4 380.4,58.0 386.4,57.9 392.3,57.5 398.3,56.7 404.2,57.1 410.1,58.6 416.1,58.4 422.0,58.4"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,104.6 47.9,102.7 53.9,102.1 59.8,101.7 65.8,99.8 71.7,100.0 77.6,99.5 83.6,98.7 89.5,99.8 95.4,99.9 101.4,99.2 107.3,98.5 113.3,97.5 119.2,96.8 125.1,96.1 131.1,96.3 137.0,95.0 142.9,93.0 148.9,92.9 154.8,91.9 160.8,91.4 166.7,90.8 172.6,89.9 178.6,89.0 184.5,87.8 190.4,87.4 196.4,86.9 202.3,85.5 208.3,85.0 214.2,84.4 220.1,84.6 226.1,83.7 232.0,82.2 237.9,82.2 243.9,81.0 249.8,80.7 255.8,80.1 261.7,78.9 267.6,78.0 273.6,77.4 279.5,76.8 285.4,75.9 291.4,76.2 297.3,75.9 303.3,75.0 309.2,74.4 315.1,73.8 321.1,72.9 327.0,72.6 332.9,72.3 338.9,72.0 344.8,70.5 350.8,70.5 356.7,70.8 362.6,69.0 368.6,70.5 374.5,69.3 380.4,69.6 386.4,69.9 392.3,68.7 398.3,69.3 404.2,69.9 410.1,70.8 416.1,69.3 422.0,70.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,185.2 47.9,184.5 53.9,183.5 59.8,182.5 65.8,181.6 71.7,184.9 77.6,183.9 83.6,183.0 89.5,177.9 95.4,176.8 101.4,175.8 107.3,174.9 113.3,173.9 119.2,172.5 125.1,170.6 131.1,169.0 137.0,167.3 142.9,165.5 148.9,163.5 154.8,161.4 160.8,159.4 166.7,157.4 172.6,155.3 178.6,153.4 184.5,151.5 190.4,149.6 196.4,147.9 202.3,146.3 208.3,144.7 214.2,143.2 220.1,141.8 226.1,140.4 232.0,139.1 237.9,138.0 243.9,136.7 249.8,135.5 255.8,134.3 261.7,133.0 267.6,131.6 273.6,130.1 279.5,128.5 285.4,127.0 291.4,125.3 297.3,123.7 303.3,122.3 309.2,120.7 315.1,119.2 321.1,117.8 327.0,116.3 332.9,114.9 338.9,113.4 344.8,112.0 350.8,110.6 356.7,109.4 362.6,108.1 368.6,107.0 374.5,105.9 380.4,104.9 386.4,103.9 392.3,103.0 398.3,104.0 404.2,113.3 410.1,100.0 416.1,99.0 422.0,98.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">91.9 岁</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">30.6 岁</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：女性出生时预期寿命：五国（1960—2024）。单位：岁；样本：1960—2024 年5国完整年度序列，共 65 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SP.DYN.LE00.FE.IN），见来源[13]；可复算数据表：docs/data-verification/wb-fin-047-life-expectancy-female.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-047-life-expectancy-male-7-zh-t wbf-fin-047-life-expectancy-male-7-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-047-life-expectancy-male-7-zh-t">男性出生时预期寿命：五国（1960—2024）</title>
<desc id="wbf-fin-047-life-expectancy-male-7-zh-d">世界银行男性出生时预期寿命（岁），1960—2024 年五国完整年度序列，共 65 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 47.9,194.6 53.9,161.4 59.8,159.1 65.8,157.0 71.7,155.0 77.6,152.7 83.6,150.2 89.5,147.6 95.4,144.9 101.4,142.2 107.3,139.1 113.3,136.4 119.2,133.8 125.1,131.7 131.1,129.6 137.0,128.4 142.9,124.9 148.9,122.9 154.8,121.0 160.8,119.3 166.7,117.7 172.6,116.3 178.6,114.8 184.5,113.5 190.4,112.3 196.4,111.3 202.3,110.2 208.3,109.2 214.2,108.1 220.1,107.1 226.1,105.7 232.0,104.2 237.9,103.1 243.9,102.1 249.8,100.7 255.8,99.2 261.7,97.9 267.6,96.6 273.6,95.3 279.5,94.3 285.4,93.1 291.4,91.9 297.3,90.8 303.3,89.7 309.2,88.7 315.1,87.7 321.1,86.3 327.0,86.2 332.9,84.8 338.9,83.6 344.8,83.1 350.8,82.2 356.7,81.3 362.6,80.6 368.6,79.8 374.5,79.1 380.4,79.5 386.4,77.6 392.3,76.8 398.3,77.0 404.2,76.2 410.1,76.3 416.1,77.1 422.0,77.0"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,104.7 47.9,103.1 53.9,103.8 59.8,104.7 65.8,104.1 71.7,104.1 77.6,104.4 83.6,103.4 89.5,106.7 95.4,104.1 101.4,103.1 107.3,102.2 113.3,102.2 119.2,101.5 125.1,99.6 131.1,97.7 137.0,96.7 142.9,95.4 148.9,95.1 154.8,93.8 160.8,93.8 166.7,92.5 172.6,91.2 178.6,90.6 184.5,90.3 190.4,90.3 196.4,90.0 202.3,89.3 208.3,89.3 214.2,88.4 220.1,88.0 226.1,87.4 232.0,86.4 237.9,86.7 243.9,86.1 249.8,85.8 255.8,83.9 261.7,82.3 267.6,81.6 273.6,81.3 279.5,80.6 285.4,80.0 291.4,79.7 297.3,79.4 303.3,77.8 309.2,77.8 315.1,77.1 321.1,76.2 327.0,75.8 332.9,74.5 338.9,73.9 344.8,73.6 350.8,73.3 356.7,73.3 362.6,72.9 368.6,73.6 374.5,74.2 380.4,74.2 386.4,73.9 392.3,73.6 398.3,80.3 404.2,82.6 410.1,78.4 416.1,75.2 422.0,72.9"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,108.8 47.9,106.6 53.9,105.9 59.8,102.8 65.8,101.3 71.7,101.1 77.6,99.1 83.6,97.3 89.5,96.9 95.4,96.4 101.4,96.0 107.3,93.3 113.3,92.2 119.2,91.6 125.1,90.1 131.1,88.3 137.0,86.9 142.9,85.2 148.9,84.3 154.8,82.7 160.8,83.1 166.7,81.6 172.6,80.3 178.6,80.3 184.5,79.2 190.4,78.5 196.4,77.0 202.3,75.8 208.3,76.0 214.2,74.8 220.1,74.8 226.1,74.2 232.0,74.3 237.9,73.7 243.9,72.7 249.8,73.3 255.8,71.3 261.7,70.7 267.6,70.8 273.6,71.0 279.5,69.0 285.4,67.9 291.4,67.1 297.3,67.0 303.3,66.1 309.2,66.3 315.1,64.9 321.1,64.3 327.0,64.0 332.9,63.0 338.9,63.1 344.8,63.5 350.8,61.9 356.7,61.0 362.6,60.1 368.6,59.3 374.5,58.6 380.4,58.2 386.4,57.7 392.3,57.2 398.3,56.7 404.2,57.0 410.1,58.3 416.1,58.2 422.0,58.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,105.0 47.9,103.3 53.9,103.0 59.8,102.7 65.8,101.3 71.7,101.3 77.6,101.1 83.6,100.6 89.5,101.7 95.4,102.5 101.4,101.9 107.3,101.2 113.3,100.7 119.2,100.1 125.1,99.0 131.1,99.7 137.0,98.2 142.9,96.5 148.9,96.7 154.8,95.6 160.8,95.1 166.7,94.2 172.6,93.2 178.6,92.3 184.5,90.8 190.4,90.4 196.4,89.6 202.3,88.5 208.3,87.8 214.2,87.2 220.1,87.7 226.1,87.1 232.0,85.5 237.9,85.1 243.9,83.9 249.8,83.2 255.8,82.3 261.7,81.0 267.6,79.4 273.6,78.4 279.5,77.8 285.4,76.2 291.4,76.5 297.3,75.8 303.3,74.9 309.2,73.9 315.1,73.3 321.1,71.7 327.0,70.7 332.9,70.4 338.9,69.7 344.8,68.4 350.8,67.8 356.7,67.8 362.6,65.9 368.6,67.2 374.5,66.2 380.4,65.9 386.4,66.2 392.3,64.9 398.3,65.9 404.2,66.8 410.1,67.1 416.1,65.9 422.0,66.5"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,169.9 47.9,169.3 53.9,168.4 59.8,167.4 65.8,166.6 71.7,170.6 77.6,169.6 83.6,168.6 89.5,162.9 95.4,161.9 101.4,160.9 107.3,159.9 113.3,158.9 119.2,157.6 125.1,155.7 131.1,154.2 137.0,152.6 142.9,151.0 148.9,149.4 154.8,147.7 160.8,146.2 166.7,144.6 172.6,143.1 178.6,141.6 184.5,140.2 190.4,138.9 196.4,137.5 202.3,136.2 208.3,135.0 214.2,133.7 220.1,132.5 226.1,131.3 232.0,130.0 237.9,128.8 243.9,127.6 249.8,126.3 255.8,125.1 261.7,123.9 267.6,122.7 273.6,121.5 279.5,120.3 285.4,119.2 291.4,117.8 297.3,116.7 303.3,115.6 309.2,114.3 315.1,113.1 321.1,111.9 327.0,110.6 332.9,109.2 338.9,107.8 344.8,106.4 350.8,104.9 356.7,103.5 362.6,102.1 368.6,100.8 374.5,99.5 380.4,98.3 386.4,97.1 392.3,96.0 398.3,98.5 404.2,107.1 410.1,93.1 416.1,92.1 422.0,91.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">85.5 岁</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">28.2 岁</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 7：男性出生时预期寿命：五国（1960—2024）。单位：岁；样本：1960—2024 年5国完整年度序列，共 65 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SP.DYN.LE00.MA.IN），见来源[14]；可复算数据表：docs/data-verification/wb-fin-047-life-expectancy-male.csv。</figcaption>
</figure>

## 练习

1. 定义长寿风险和年金化。
2. 本金 100 万元、利率 3%、25 年，年付额约多少？
3. 费用率 1% 后年付额约多少？
4. 固定年金与通胀调整年金如何权衡？
5. 终身年金与固定期限年金各保什么风险？
6. 年金有哪些费用和对手方风险？
7. 判断：用平均余命判断年金是否划算，忽略了什么？
8. 年金给付率越高，可能来自哪些假设或风险承担的变化？
9. 为什么完全指数化年金的初始给付通常更低？
10. 为什么年金只应覆盖必需支出缺口，而不是全部退休支出？
11. 固定、指数和递延三种年金各自解决什么问题？
12. **图表解读。** 观察图 1“把储蓄换成终身现金流”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
13. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“长寿风险”的常见误读，用一个反例或数量级估算说明它为什么不成立。
14. **来源复核（高阶）。** 在《长寿风险与年金：把积蓄换成终身现金流》中，核心来源[1]《Principles of Finance 2e, 8.2 Annuities》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
15. **跨文综合（高阶）。** 本文「关联」指出：先修 FIN-031；对照 FIN-030；相邻 FIN-036、FIN-032。请结合《长寿风险与年金：把积蓄换成终身现金流》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**14.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 8.2 Annuities》（https://openstax.org/books/principles-finance-2e/pages/8-2-annuities，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**15.** 参考答案：先修 FIN-031；对照 FIN-030；相邻 FIN-036、FIN-032。结合本文的核心内容：长寿风险指个人寿命超过储蓄所能支撑年限的风险。 作答时还应写出边界或反例：边界三：税收与遗产规则。 年金领取可能按普通收入纳税，遗产安排受限；要结合税务和继承规划。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

先修 FIN-031；对照 FIN-030；相邻 FIN-036、FIN-032。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-047-01"></div>

<div data-photo="PH-FIN-047-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 支持年金定义、现值与支付公式。 |
| [2] FINRA | 支持固定、变额与指数年金的类型和费用。 |
| [3] Consumer Financial Protection Bureau | 支持退休规划、社会保障与个人储蓄。 |
| [4] OECD Publishing | 支持各国养老金体系结构与长寿风险分担。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Average time to clear imports through customs (days)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Secondary income receipts (BoP, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Net ODA received (% of imports of goods, services and primary income)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Adjusted savings: mineral depletion (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Adjusted savings: mineral depletion (% of GNI)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国寿命延长如何放大年金与长寿风险；出生时预期寿命是时期生命表指标，不等于当前 65 岁人群的剩余寿命。 |
| [13] 世界银行 | 用于展示五国女性寿命延长的长期轨迹；女性平均寿命高于男性会延长丧偶与护理期，但个体寿命仍存在很大不确定性。 |
| [14] 世界银行 | 用于展示五国男性寿命与女性寿命的相对变化；男女寿命差是年金定价与退休规划的重要参数，但群体平均值不能预测个人寿命。 |

## 来源

1. Julie Dahlquist; Rainford Knight, *Principles of Finance 2e, 8.2 Annuities*. OpenStax, accessed 2026-10-30. <https://openstax.org/books/principles-finance-2e/pages/8-2-annuities>
2. FINRA, *Annuities*. FINRA, accessed 2026-11-21. <https://www.finra.org/investors/investing/investment-products/annuities>
3. Consumer Financial Protection Bureau, *Planning for retirement*. Consumer Financial Protection Bureau, accessed 2026-10-30. <https://www.consumerfinance.gov/consumer-tools/retirement/>
4. OECD, *Pensions at a Glance 2025: Architecture of national pension systems*. OECD Publishing, accessed 2026-11-21. <https://www.oecd.org/en/publications/pensions-at-a-glance-2025_e40274c1-en/full-report/architecture-of-national-pension-systems_2850d0fe.html>
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Average time to clear imports through customs (days) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.CUS.DURS.IM>（访问日期：2026-12-19）
8. World Bank. *Secondary income receipts (BoP, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BX.TRF.CURR.CD>（访问日期：2026-12-19）
9. World Bank. *Net ODA received (% of imports of goods, services and primary income) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.ODA.ODAT.MP.ZS>（访问日期：2026-12-19）
10. World Bank. *Adjusted savings: mineral depletion (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.DMIN.CD>（访问日期：2026-12-19）
11. World Bank. *Adjusted savings: mineral depletion (% of GNI) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.DMIN.GN.ZS>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator SP.DYN.LE00.IN: Life expectancy at birth, total (years)*. World Bank. <https://data.worldbank.org/indicator/SP.DYN.LE00.IN>（访问日期：2026-12-21）
13. World Bank. *World Bank Open Data indicator SP.DYN.LE00.FE.IN: Life expectancy at birth, female (years)*. World Bank. <https://data.worldbank.org/indicator/SP.DYN.LE00.FE.IN>（访问日期：2026-12-21）
14. World Bank. *World Bank Open Data indicator SP.DYN.LE00.MA.IN: Life expectancy at birth, male (years)*. World Bank. <https://data.worldbank.org/indicator/SP.DYN.LE00.MA.IN>（访问日期：2026-12-21）
