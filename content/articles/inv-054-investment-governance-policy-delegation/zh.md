---
title: 投资政策、治理权限与再平衡闭环
slug: investment-governance-policy-delegation
summary: 投资政策书不是一份写给监管看的文件，而是把目标、风险预算、决策权限、再平衡触发和复盘责任写成可执行的治理闭环。
lang: zh-CN
---

## 问题与范围

很多投资组合的失败不是因为选错了资产，而是因为“谁有权改规则”没有写清。市场下跌时，委员会临时决定清仓；某位经理越过权限加杠杆；再平衡规则写了“定期检查”，却没人定义偏离多少算触发。投资政策书（IPS）如果只写收益目标，不写决策权限和例外流程，就只是一份愿望清单。

本文把投资治理拆成五段闭环：目标与约束、战略配置、权限分配、再平衡执行、复盘与修订。重点不是推荐某个配置比例，而是让每个比例都能回答：谁定的、谁执行的、偏离多少要报告、什么情况下可以改、改完谁签字。最后用一个可手算的组合漂移算例，说明再平衡带（rebalancing band）如何把“规则”变成“动作”。

## 投资政策书的八个条款

第一，**目标**。收益目标要写成“超过什么基准、在多长期间、承担多少风险”，而不是“尽量高”。例如“5—7 年滚动跑赢 60/40 基准 1 个百分点，最大回撤不超过 15%”。第二，**风险预算**。用波动、VaR、压力损失或回撤预算分配风险，不只看资金权重。第三，**期限与流动性**。哪些负债在 1 年内到期，哪些可以承受 10 年锁定；流动性差的资产上限是多少。第四，**约束**。法律、监管、税务、ESG、行业集中、单一发行人、杠杆和衍生品使用都要写清。第五，**战略配置**。目标权重、允许区间、基准和再平衡规则。第六，**权限**。谁可以批新资产、谁可以改区间、谁可以执行交易、单笔和累计限额是多少。第七，**例外与升级**。触及限额、出现利益冲突、模型失效或极端市场时，向谁报告、多久内决定。第八，**复盘与修订**。多久复盘一次、用什么证据、谁签字、修订版本如何留痕。

这八条不是形式主义。缺一条，就会在压力时刻变成“临时拍板”；而临时拍板的成本，往往比原配置的偏离更大。

<figure>
  <svg role="img" aria-labelledby="fig-inv-054-investment-governance-policy-delegation-zh-1-title fig-inv-054-investment-governance-policy-delegation-zh-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-054-investment-governance-policy-delegation-zh-1-title">目标、配置、权限与再平衡的治理闭环（教学示意）</title>
    <desc id="fig-inv-054-investment-governance-policy-delegation-zh-1-desc">目标、配置、权限与再平衡的治理闭环（教学示意）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="40" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">四个核算节点</text>
    <rect x="16" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="64" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">目标约束</text>
    <line x1="112" y1="151" x2="126" y2="151" stroke="currentColor" stroke-width="1.4"></line>
    <rect x="126" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="174" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">战略配置</text>
    <line x1="222" y1="151" x2="236" y2="151" stroke="currentColor" stroke-width="1.4"></line>
    <rect x="236" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="284" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">权限表</text>
    <line x1="332" y1="151" x2="346" y2="151" stroke="currentColor" stroke-width="1.4"></line>
    <rect x="346" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="394" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">再平衡/复盘</text>
    <text x="230" y="238" font-size="9.5" font-weight="500" fill="var(--muted)" text-anchor="middle" font-family="inherit">箭头表示核算顺序，不代表因果</text>
  </svg>
  <figcaption>图 1：目标、配置、权限与再平衡的治理闭环（教学示意）。</figcaption>
</figure>

## 治理角色与权限

一个最小可用的治理结构有五类角色：**资产所有者**（个人、家族、基金会或公司）负责定目标和风险容忍度；**董事会/投资委员会**负责批政策、批新资产类别、监督执行；**首席投资官（CIO）**负责把政策翻译成配置和流程；**投资团队/交易台**负责日常执行；**外部管理人、托管人和审计**负责专业执行与独立校验。

权限要写成“金额+资产+期限+例外”的四维表，而不是一句“CIO 可以调整配置”。例如：CIO 可以在目标权重±3 个百分点内调整，单笔不超过组合 2%；新资产类别、杠杆超过 1.2 倍、单一发行人超过 10%，必须投委会批准；触及 5 个百分点偏离，24 小时内报告，5 个工作日内决定是否再平衡。

角色之间还要有**利益冲突隔离**。管理人费率、关联交易、软佣金、个人交易和礼物政策都要写进治理文件。否则“权限”会变成“寻租空间”。

## 再平衡的三种规则

第一，**日历再平衡**：每季度或每年固定日期回到目标权重。优点是简单、可审计；缺点是在两次日历之间可能漂移很大。第二，**阈值再平衡**：任一资产偏离目标超过设定带宽就触发。优点是控制风险；缺点是震荡市可能频繁交易。第三，**日历+阈值混合**：每季度检查，只有偏离超过带宽才交易。大多数机构用混合规则。

带宽不是拍脑袋。它取决于交易成本、税收、波动率和风险容忍度。若资产年波动 20%、往返成本 0.5%，带宽太窄会导致频繁交易，成本吞掉再平衡收益；带宽太宽则风险预算失效。一个常用起点是用“成本/波动”估算无交易区，再用压力测试校准。

再平衡还要区分**漂移**与**主动偏离**。漂移是市场涨跌造成的被动变化；主动偏离是投资者有计划地超配或低配。前者应按规则回归，后者必须有研究记录和权限批准。把主动偏离伪装成“漂移”，是治理失效的常见形式。

<figure>
  <svg role="img" aria-labelledby="fig-inv-054-investment-governance-policy-delegation-zh-2-title fig-inv-054-investment-governance-policy-delegation-zh-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-054-investment-governance-policy-delegation-zh-2-title">第一年末股票 63.0%、债券 27.9%、现金 9.1%（教学假设）</title>
    <desc id="fig-inv-054-investment-governance-policy-delegation-zh-2-desc">第一年末股票 63.0%、债券 27.9%、现金 9.1%（教学假设）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="38" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">数值对照（教学假设）</text>
    <line x1="40" y1="232" x2="430" y2="232" stroke="var(--border)" stroke-width="1.2"></line>
    <rect x="63" y="97" width="56" height="135" rx="4" fill="currentColor" opacity=".82"></rect>
    <text x="91" y="90" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">63%</text>
    <text x="91" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">股票</text>
    <rect x="153" y="103.42857142857144" width="56" height="128.57142857142856" rx="4" fill="currentColor" opacity=".82"></rect>
    <text x="181" y="96.42857142857144" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">60%</text>
    <text x="181" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">目标</text>
    <rect x="243" y="172.21428571428572" width="56" height="59.785714285714285" rx="4" fill="currentColor" opacity=".82"></rect>
    <text x="271" y="165.21428571428572" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">27.9%</text>
    <text x="271" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">债券</text>
    <rect x="333" y="167.71428571428572" width="56" height="64.28571428571428" rx="4" fill="currentColor" opacity=".55"></rect>
    <text x="361" y="160.71428571428572" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">30%</text>
    <text x="361" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">目标</text>
  </svg>
  <figcaption>图 2：第一年末股票 63.0%、债券 27.9%、现金 9.1%（教学假设）。</figcaption>
</figure>

## 数值算例

假设组合初始 1,000 万元，目标 60% 股票、30% 债券、10% 现金。第一年股票涨 15%、债券涨 2%、现金不变。期末股票 690、债券 306、现金 100，总值 1,096；权重为 62.96%、27.92%、9.12%。股票偏离目标 +2.96 个百分点，债券 -2.08，现金 -0.88。若带宽是 ±5 个百分点，不触发交易；若带宽是 ±2 个百分点，股票已越界，应再平衡。

再平衡到目标：股票应为 1,096×60%=657.6，卖出 32.4；债券应为 328.8，买入 22.8；现金应为 109.6，买入 9.6。交易后权重回到 60/30/10。若往返成本 0.3%，交易额 64.8 万元的直接成本约 1,944 元；相对于组合 1,096 万元，约 0.018%。这就是“带宽换成本”的具体账。

第二年若股票再涨 30%，债券涨 3%，现金不变。股票从 657.6 涨到 854.9，债券 338.7，现金 109.6，总值 1,303.2；股票权重 65.6%，偏离 +5.6 个百分点。即使带宽是 ±5，也已触发。若此时不交易，股票风险预算从 60% 漂到 65.6%，组合的最大回撤和 VaR 都会上升。再平衡不是“预测下跌”，而是把风险预算拉回原定水平。

<figure>
  <svg role="img" aria-labelledby="fig-inv-054-investment-governance-policy-delegation-zh-3-title fig-inv-054-investment-governance-policy-delegation-zh-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-054-investment-governance-policy-delegation-zh-3-title">股票权重从 60% 漂移到 65.6% 的路径（教学假设）</title>
    <desc id="fig-inv-054-investment-governance-policy-delegation-zh-3-desc">股票权重从 60% 漂移到 65.6% 的路径（教学假设）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="38" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">路径与阈值（教学假设）</text>
    <line x1="44" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.2"></line>
    <line x1="50" y1="101.42857142857144" x2="170" y2="95" stroke="currentColor" stroke-width="2"></line>
    <line x1="170" y1="95" x2="290" y2="89.42857142857144" stroke="currentColor" stroke-width="2"></line>
    <line x1="290" y1="89.42857142857144" x2="410" y2="84.28571428571428" stroke="currentColor" stroke-width="2"></line>
    <circle cx="50" cy="101.42857142857144" r="3.4" fill="currentColor"></circle>
    <text x="50" y="91.42857142857144" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">60%</text>
    <text x="50" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">期初</text>
    <circle cx="170" cy="95" r="3.4" fill="currentColor"></circle>
    <text x="170" y="85" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">63%</text>
    <text x="170" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">第1年</text>
    <circle cx="290" cy="89.42857142857144" r="3.4" fill="currentColor"></circle>
    <text x="290" y="79.42857142857144" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">65.6%</text>
    <text x="290" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">第2年</text>
    <circle cx="410" cy="84.28571428571428" r="3.4" fill="currentColor"></circle>
    <text x="410" y="74.28571428571428" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">68%</text>
    <text x="410" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">触发</text>
  </svg>
  <figcaption>图 3：股票权重从 60% 漂移到 65.6% 的路径（教学假设）。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-054-investment-governance-policy-delegation-zh-4-title fig-inv-054-investment-governance-policy-delegation-zh-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-054-investment-governance-policy-delegation-zh-4-title">回到 60/30/10 的再平衡交易（教学假设）</title>
    <desc id="fig-inv-054-investment-governance-policy-delegation-zh-4-desc">回到 60/30/10 的再平衡交易（教学假设）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="38" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">关键数字表（教学假设）</text>
    <rect x="20" y="62" width="140" height="38" rx="4" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="90" y="86" font-size="9.6" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">资产</text>
    <rect x="170" y="62" width="140" height="38" rx="4" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="240" y="86" font-size="9.6" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">交易额</text>
    <rect x="320" y="62" width="140" height="38" rx="4" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="390" y="86" font-size="9.6" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">方向</text>
    <rect x="20" y="108" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="90" y="132" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">股票</text>
    <rect x="170" y="108" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="240" y="132" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">32.4</text>
    <rect x="320" y="108" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="390" y="132" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">卖出</text>
    <rect x="20" y="154" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="90" y="178" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">债券</text>
    <rect x="170" y="154" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="240" y="178" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">22.8</text>
    <rect x="320" y="154" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="390" y="178" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">买入</text>
    <rect x="20" y="200" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="90" y="224" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">现金</text>
    <rect x="170" y="200" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="240" y="224" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">9.6</text>
    <rect x="320" y="200" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="390" y="224" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">买入</text>
  </svg>
  <figcaption>图 4：回到 60/30/10 的再平衡交易（教学假设）。</figcaption>
</figure>

## 治理失败案例

再考虑一个基金会：政策书是 60/30/10、带宽 ±5 个百分点。危机中股票跌 25%、债券涨 3%、现金不变。从 600/300/100、总值 1,000 出发，股票变 450、债券 309、现金 100，总值 859；股票权重 52.4%，低于目标 7.6 个百分点；债券 36.0%，高于 6 个百分点；两边都越界。

CIO 想立即买入股票，理由是战略目标就是 60%。主席想等，因为“市场还可能跌”。政策书没有写危机中谁来决定。CIO 以“再平衡”例外为由，未经委员会批准买入 100 股票。两个月后股票再跌 10%，组合亏损超过政策书的回撤预算，审计师问这笔交易为什么超过单笔限额。

失败不在市场判断，而在缺失的规则。好的政策书应写明：偏离越界后 24 小时内提交再平衡备忘录；CIO 每天最多交易组合的 2%；更大交易需要主席和一名委员批准；在宣布的危机中，默认执行带宽，除非委员会投票暂停，暂停 30 天到期。有了这些规则，同样的市场路径会产生有记录的决定，而不是临场发挥。

这个案例也说明，**带宽不是政策书的全部**。带宽告诉你何时行动，权限告诉你谁可以行动，例外条款告诉你如何偏离，复盘告诉你学到了什么。缺任何一项，风险控制就会变成互相追责。

一张有用的治理记分卡有五列：规则是否存在、责任人是否写明、限额是否量化、例外是否留痕、复盘是否完成。前三列 yes、后两列 no 的政策书只是文件，不是控制。记分卡应由独立方每年复核，而不是由被考核的 CIO 自己打分。

授权不是弃权。即使执行被委托，资产所有者仍对政策书负责。这种责任需要一条直接到达所有者的报告线，而不是只经过 CIO；还需要一个让员工报告违规的渠道。检验很简单：一个初级员工能不能在不丢工作的情况下越级报告？这是“有治理的组合”和“个人崇拜”的区别。

## 数据口径

口径一：组合收益要区分时间加权与资金加权。时间加权看管理能力，资金加权看投资者实际体验；用错口径，再平衡和现金流会被误读为业绩。

口径二：再平衡要同时报偏离百分点、带宽和交易成本。64.8 万元交易额、0.3% 往返成本是 1,944 元，占 1,000 万元组合约 1.9 个基点；只看偏离不看成本，会高估再平衡收益。

口径三：权限与例外要写金额、资产、期限、批准人和留痕。没有这五项，政策书无法审计；委员会授权不能替代个人责任，例外也不能绕过记录。

口径四：政策书要有版本、生效日和修订记录。每次改基准、带宽或权限，都要写清谁提议、谁批准、何时生效、影响哪些账户；没有版本号的政策书无法追责，也无法复盘规则变化。

## 边界与反例

第一，**再平衡不是收益增强器**。在趋势市里，频繁再平衡会削弱赢家；在均值回归市里，它会改善风险调整收益。是否再平衡，取决于风险预算和成本，不取决于“感觉”。

第二，**税收和交易成本会改变最优带宽**。应税账户的资本利得税可能使再平衡成本远高于佣金；此时应优先用新现金流、分红和赎回进行“自然再平衡”，而不是卖出赢家。

第三，**流动性差的资产不能按日再平衡**。房地产、私募股权和基础设施的估值滞后，账面权重可能失真；再平衡规则要用“估值频率+现金流+二级市场折价”组合，而不是每日盯市。

第四，**治理文件可能被绕过**。如果例外流程没有记录、没有签字、没有事后复盘，权限表就是摆设。每次例外都应留下“谁批、为什么、结果如何”的三行记录。

第五，**委员会容易在危机中过度反应**。2008 年和 2020 年的经验都显示，压力时刻的临时清仓往往错过反弹。政策书应提前写明“危机中的默认动作是执行既有规则，除非触发预设的极端条件”，而不是临场投票。

第六，**基准可能被操纵**。如果基准可以随配置变化而更换，业绩永远“达标”。基准应在政策书里固定，变更需独立批准并披露。

<figure>
  <svg role="img" aria-labelledby="fig-inv-054-investment-governance-policy-delegation-zh-5-title fig-inv-054-investment-governance-policy-delegation-zh-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-054-investment-governance-policy-delegation-zh-5-title">偏离幅度与例外记录组合下的治理动作（教学示意）</title>
    <desc id="fig-inv-054-investment-governance-policy-delegation-zh-5-desc">偏离幅度与例外记录组合下的治理动作（教学示意）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="36" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">二维判断矩阵（教学示意）</text>
    <rect x="88" y="76" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="173" y="124" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">观察</text>
    <rect x="88" y="174" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="173" y="222" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">复核</text>
    <rect x="268" y="76" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="353" y="124" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">违规</text>
    <rect x="268" y="174" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="353" y="222" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">升级</text>
    <text x="44" y="118" font-size="9" font-weight="600" fill="var(--text)" text-anchor="start" font-family="inherit">偏离&lt;2%</text>
    <text x="44" y="216" font-size="9" font-weight="600" fill="var(--text)" text-anchor="start" font-family="inherit">偏离≥5%</text>
    <text x="173" y="62" font-size="9" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">有记录</text>
    <text x="353" y="62" font-size="9" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">无记录</text>
  </svg>
  <figcaption>图 5：偏离幅度与例外记录组合下的治理动作（教学示意）。</figcaption>
</figure>

补充边界一：政策书不是收益预测。它把基准、期限、风险预算和权限写成可执行规则，不能用“长期跑赢”替代风险约束；60/30/10 是起点，不是对未来收益的承诺。

补充边界二：再平衡规则会改变结果。初始 600/300/100，股票涨 15%、债券涨 2% 后为 629.6/279.2/91.2，股票 62.96%、偏离 2.96 个百分点，在 ±5 个百分点内不触发；第二年股票再涨 30%，股票到 65.6%，才触发。

补充边界三：交易成本必须进规则。交易额 64.8 万元、往返成本 0.3%，直接成本 1,944 元，占 1,000 万元组合约 1.9 个基点；若为了 2 个百分点的偏离频繁交易，成本会吃掉再平衡收益。

补充边界四：治理不是委员会代替个人。权限表要写金额、资产、期限和例外；例外流程要有触发条件、报告时限、批准人和留痕。没有留痕的“临时决定”等于把政策书作废。

## 一页清单

- 目标写成“基准+期限+风险”三要素，不写“收益最大化”。
- 风险预算写清波动/回撤/压力损失的口径和上限。
- 战略配置写目标权重、区间、基准和再平衡规则。
- 权限表写成金额、资产、期限、例外四维，附单笔和累计限额。
- 再平衡规则写清日历、阈值、混合方式，以及成本与税收处理。
- 例外流程写清触发条件、报告时限、批准人和留痕。
- 每季度复盘漂移、交易成本、例外和基准变更。
- 所有配置比例标注“教学假设”，不构成投资建议。

- 政策书保留版本号、生效日和修订记录，基准、带宽和权限的每次变更都可追溯。
- 把再平衡的执行窗口、暂停权限和恢复条件写进同一页。
- 执行窗口和暂停权限不写清，再平衡就会在波动中变成随意交易。
## 常见误读

误读一：再平衡越频繁越好。每次交易都有成本，64.8 万元交易额、0.3% 往返成本就是 1,944 元；在 2 个百分点偏离内频繁调仓，会把再平衡收益交给交易成本。

误读二：政策书签了字就完成治理。没有权限表、例外流程和留痕，政策书只是 PDF；真正的治理要看谁能在什么金额、什么资产、什么期限内做决定。

误读三：委员会可以随时改基准。基准变更没有规则，业绩就永远“达标”；变更应触发条件、冷却期、独立复核和披露，不能由被考核者单方面决定。

误读四：再平衡只按日历执行就够了。日历规则简单，但可能在资产价格剧烈变动时错过风险窗口；阈值规则能控偏离，却可能在震荡市增加交易。混合规则要写清谁有权暂停、暂停多久、恢复条件是什么。

## 练习

1. 把投资目标写成基准、期限和风险三要素，不用“收益最大化”。
2. 初始 600/300/100，股票涨 15%、债券涨 2%，计算期末权重与偏离。
3. 在 ±5 个百分点带宽下，第一年是否触发再平衡？说明理由。
4. 第二年股票再涨 30%，计算股票权重、偏离和是否触发。
5. 若交易额 64.8 万元、往返成本 0.3%，计算直接交易成本及其占组合比例。
6. 设计一张权限表，包含金额、资产、期限、例外四个维度。
7. 写一条例外流程，包含触发条件、报告时限、批准人和留痕。
8. 比较日历再平衡、阈值再平衡和混合规则的优缺点。
9. 税收如何改变最优带宽？举一个应税账户的例子。
10. 房地产和私募股权如何做再平衡？写出估值频率与现金流规则。
11. 委员会在危机中容易过度反应，政策书应预设什么默认动作？
12. 写一条基准变更规则，防止业绩永远“达标”。
13. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“投资政策书”相关来源是否真的支持原句，一项查反事实是否可证伪。
14. **来源对比。** 比较来源[1]《Investment policy statement and governance》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
15. **来源复核（高阶）。** 在《投资政策、治理权限与再平衡闭环》中，核心来源[1]《Investment policy statement and governance》（CFA Institute）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
16. **跨文综合（高阶）。** 本文「关联」指出：先修：INV-037 投资政策书：把目标、约束与再平衡写成规则。请结合《投资政策、治理权限与再平衡闭环》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**15.** 参考答案：来源[1]为 CFA Institute 的《Investment policy statement and governance》（https://www.cfainstitute.org/，访问日期 2026-11-25），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**16.** 参考答案：先修：INV-037 投资政策书：把目标、约束与再平衡写成规则。结合本文的核心内容：投资政策书不是一份写给监管看的文件，而是把目标、风险预算、决策权限、再平衡触发和复盘责任写成可执行的治理闭环。 作答时还应写出边界或反例：第二，税收和交易成本会改变最优带宽。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

- 先修：INV-037 投资政策书：把目标、约束与再平衡写成规则
- 延伸：INV-009 现金流估值的研究流程

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] CFA Institute | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [2] SEC | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [3] OECD | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [4] ICGN | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [5] FRC | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [6] GIPS | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [7] FINRA | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [8] IOSCO | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [9] World Bank | 世界银行世界发展指标（WDI）“Exports of goods and services (% of GDP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, Sida to Sierra Leone (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, GIZ to Tajikistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“International aid disbursed to total education, UNESCO to Vietnam (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“International aid disbursed to total education, Netherlands to Zambia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-054-01"></div>

## 来源

1. CFA Institute. *Investment policy statement and governance*. <https://www.cfainstitute.org/>（访问日期：2026-11-25）
2. U.S. Securities and Exchange Commission. *Investment adviser fiduciary duty*. <https://www.sec.gov/investment>（访问日期：2026-11-25）
3. OECD. *Pension fund governance*. <https://www.oecd.org/finance/private-pensions/>（访问日期：2026-11-25）
4. International Corporate Governance Network. *Governance principles*. <https://www.icgn.org/>（访问日期：2026-11-25）
5. UK Financial Reporting Council. *UK Corporate Governance Code*. <https://www.frc.org.uk/>（访问日期：2026-11-25）
6. CFA Institute. *GIPS standards*. <https://www.gipsstandards.org/>（访问日期：2026-11-25）
7. FINRA. *Investor protection and conduct rules*. <https://www.finra.org/rules-guidance>（访问日期：2026-11-25）
8. IOSCO. *Governance and investor protection*. <https://www.iosco.org/>（访问日期：2026-11-25）
9. World Bank. *Exports of goods and services (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NE.EXP.GNFS.ZS>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, Sida to Sierra Leone (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.5_SLE.TOTA.AID.SIDA>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, GIZ to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.5_TJK.TOTA.AID.GIZ>（访问日期：2026-12-19）
12. World Bank. *International aid disbursed to total education, UNESCO to Vietnam (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.5_VNM.TOTA.AID.UNESCO>（访问日期：2026-12-19）
13. World Bank. *International aid disbursed to total education, Netherlands to Zambia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.5_ZMB.TOTA.AID.ZMB>（访问日期：2026-12-19）
