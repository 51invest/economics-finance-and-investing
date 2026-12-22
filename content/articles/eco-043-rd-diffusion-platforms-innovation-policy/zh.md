---
lang: zh-CN
title: 研发、扩散与平台：创新政策的收益与边界
slug: rd-diffusion-platforms-innovation-policy
summary: >-
  研发的社会收益常高于私人收益，知识外溢造成私人投资不足；专利、补贴、公共研究和标准是不同工具。平台与人工智能又用网络效应、数据和规模改变创新收益的分配，政策要同时看激励、扩散和进入。
---


## 定义

**创新**（innovation）是显著改进的新产品或新流程，并且已经投放市场或投入使用；只有发明、没有采用和商业化，不算创新[1]。**研发**（research and development）是把资金和人力投入新知识、新产品或新流程的活动，结果高度不确定。**知识外溢**（knowledge spillover）是一个主体创造的知识被其他主体部分吸收，创造者无法收回全部社会收益[1]。**技术扩散**（diffusion）是采用者把新技术、新流程和组织方式落到生产中的过程。

**平台**（platform）连接两侧或多侧用户，网络效应、转换成本和数据积累会改变进入与定价；**人工智能**（AI）则把预测、自动化和数据依赖带入生产过程，其生产率效果取决于数据、技能和组织互补[2][3]。

## 直觉

一家企业投入 1 亿元研发新工艺。成功后，企业获得的私人收益约为 1,200 万元；但工艺知识会通过员工流动、供应商学习和论文扩散，给上下游带来约 1,800 万元的社会收益。私人账本只记 1,200 万元，社会账本记 1,800 万元，差额 600 万元就是外溢。若企业只能收回 12%，它会在社会仍值得投入的项目上少投。

专利能提高私人回收率，但保护期太长会让后续创新支付更高许可费；补贴能降低前期成本，却可能补贴本来就会发生的项目；公共研究能直接生产知识，但扩散机制决定它能否被企业用上。平台则不同：它不靠专利，而靠用户规模和网络效应建立壁垒，政策要同时看效率、进入和数据权利。

## 正式表达

设研发项目成本为 \(K\)，私人收益率为 \(r_p\)，社会收益率为 \(r_s\)，外溢为：

\[
s = r_s - r_p
\]

私人投资不足的缺口可写成：

\[
Gap = (r_s-r_p)K
\]

若政府给项目补贴 \(S\)，私人收益率变为 \(r_p + S/K\)。要让私人收益接近社会收益，补贴率应约为 \(s\)，但补贴还有行政成本、寻租和重复投入，不能把“补贴率等于外溢率”当成唯一最优。

专利可以写成期限 \(T\) 的排他权：期限越长，私人回收越高，但后续创新者的许可成本也越高。最优期限取决于创新的累积性、许可市场和替代技术，不存在统一年限（本文判断，依据创新与知识产权的经济学逻辑）。

平台的平均成本随用户数下降：

\[
AC(N) = \frac{F}{N} + v
\]

其中 \(F\) 是固定成本，\(v\) 是每用户可变成本，\(N\) 是用户数。固定成本被更多用户摊薄，是规模经济的来源；网络效应还会让需求随用户数上升，二者叠加可能形成进入壁垒。

## 适用条件

1. 外溢必须可识别：基础研究、通用技术的外溢较大，定制化应用的外溢较小；不能把所有研发都当成同一收益率[1]。
2. 补贴要有附加性：补贴本来就会发生的项目，社会增量接近零；只有改变投资决策的补贴才产生额外研发（本文判断）。
3. 专利保护要与行业匹配：累积性强的行业过强保护会阻碍后续创新；弱保护又可能减少前期投入[1]。
4. 扩散需要互补资产：数据、技能、流程改造和管理能力缺一项，技术投入可能不转化为生产率[2]。
5. 平台竞争要看多归属、转换成本和数据可携带性；只看用户规模会把网络效应误当成永久垄断（本文判断）。
6. 评估要区分私人与社会回报，并处理失败项目、选择偏差和滞后；单年专利数或研发支出不能直接证明创新效果[3]。

## 例子与计算

假设一个研发项目成本 1 亿元，成功后私人净收益 1,200 万元，社会净收益 1,800 万元。私人收益率 12%，社会收益率 18%，外溢 6 个百分点。

| 项目 | 数值 |
| --- | ---: |
| 研发成本 | 10,000 万元 |
| 私人净收益 | 1,200 万元 |
| 社会净收益 | 1,800 万元 |
| 外溢缺口 | 600 万元 |
| 对齐外溢的补贴率 | 6% |

若补贴 600 万元，私人收益变为 1,800 万元，与社会收益对齐；但补贴的行政成本若为 100 万元，社会净收益只剩 1,700 万元。补贴不是把 600 万元从政府搬到企业那么简单，它还要消耗评估、申报和监管资源。以上为教学假设，不是实际研发统计。

扩散算例：100 家企业，采用新流程需要一次性成本。成本为 18 万元时，只有 20 家愿意采用；成本降到 12 万元时，60 家采用；降到 8 万元时，90 家采用。采用成本每降 6 万元，采用者增加约 30–40 家。这个阶梯说明扩散不是自动的：即使技术相同，采用成本、技能和预期收益决定谁先用、谁后用。数字为教学假设。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-rd-mech-title fig-rd-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-rd-mech-title">研发外溢如何传导为私人投资不足</title>
    <desc id="fig-rd-mech-desc">企业投入 1 亿元研发，私人收益 1,200 万元，社会收益 1,800 万元；600 万元外溢无法被企业收回，私人投资低于社会最优。教学机制链。</desc>
    <rect x="14" y="42" width="128" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="66" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">研发投入</text>
    <text x="26" y="88" font-size="10" fill="var(--muted)" font-family="inherit">1 亿元</text>
    <text x="26" y="106" font-size="10" fill="var(--muted)" font-family="inherit">高风险、长周期</text>
    <rect x="166" y="42" width="128" height="78" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="178" y="66" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">知识外溢</text>
    <text x="178" y="88" font-size="10" fill="var(--muted)" font-family="inherit">员工、供应商、论文</text>
    <text x="178" y="106" font-size="10" fill="var(--muted)" font-family="inherit">社会收益 +600 万</text>
    <rect x="318" y="42" width="128" height="78" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="330" y="66" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">私人投资不足</text>
    <text x="330" y="88" font-size="10" fill="var(--muted)" font-family="inherit">私人 12% / 社会 18%</text>
    <text x="330" y="106" font-size="10" fill="var(--muted)" font-family="inherit">项目数量偏少</text>
    <line x1="142" y1="81" x2="166" y2="81" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="294" y1="81" x2="318" y2="81" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="148" width="432" height="52" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="172" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">私人收益 &lt; 社会收益 → 外溢缺口 → 私人研发偏少</text>
    <text x="28" y="191" font-size="10" fill="var(--muted)" font-family="inherit">专利、补贴、公共研究都是把私人收益拉近社会收益的工具。</text>
    <rect x="14" y="216" width="432" height="56" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="240" font-size="10.5" fill="var(--text)" font-family="inherit">扩散环节：知识只有被采用，才进入生产率</text>
    <text x="28" y="259" font-size="10" fill="var(--muted)" font-family="inherit">采用成本、技能和组织改造决定扩散速度。</text>
  </svg>
  <figcaption>图 1：研发外溢传导为私人投资不足的机制链。1 亿元投入带来私人收益 1,200 万元、社会收益 1,800 万元，600 万元外溢无法被企业收回；教学机制图，数字为假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-rd-calc-title fig-rd-calc-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-rd-calc-title">研发项目的私人收益、社会收益与补贴算例</title>
    <desc id="fig-rd-calc-desc">成本 1 亿元；私人净收益 1,200 万元，社会净收益 1,800 万元，外溢 600 万元；6% 补贴把私人收益拉到 1,800 万元，但 100 万元行政成本使社会净收益降到 1,700 万元。单位万元，教学算例。</desc>
    <line x1="70" y1="222" x2="430" y2="222" stroke="var(--border)" stroke-width="1.2"></line>
    <rect x="96" y="132" width="64" height="90" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <rect x="200" y="90" width="64" height="132" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="304" y="90" width="64" height="132" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <rect x="408" y="166" width="20" height="56" fill="var(--surface)" stroke="var(--border)"></rect>
    <g fill="var(--text)" font-size="10" font-family="inherit" text-anchor="middle">
      <text x="128" y="124">1,200</text>
      <text x="232" y="82">1,800</text>
      <text x="336" y="82">1,800</text>
      <text x="418" y="158">1,700</text>
      <text x="128" y="242">私人收益</text>
      <text x="232" y="242">社会收益</text>
      <text x="336" y="242">补贴后私人</text>
      <text x="418" y="242">扣行政成本</text>
    </g>
    <text x="70" y="24" font-size="10.5" fill="var(--muted)" font-family="inherit">单位：万元；研发成本 10,000 万元，外溢 600 万元</text>
    <text x="70" y="286" font-size="10" fill="var(--muted)" font-family="inherit">6% 补贴对齐外溢；100 万元行政成本使社会净收益降为 1,700 万元。教学算例。</text>
  </svg>
  <figcaption>图 2：研发项目的私人收益、社会收益与补贴算例。私人净收益 1,200 万元，社会净收益 1,800 万元，外溢 600 万元；6% 补贴使私人收益对齐，但行政成本会吞掉一部分社会收益。单位为万元，数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-rd-compare-title fig-rd-compare-desc" viewBox="0 0 460 330" width="100%">
    <title id="fig-rd-compare-title">研发补贴、专利、公共研究与平台规则的对比</title>
    <desc id="fig-rd-compare-desc">补贴降低前期成本但需评估附加性；专利提高私人回收但抬高后续许可成本；公共研究直接生产知识但依赖扩散；平台规则关注网络效应、数据与进入。教学对比。</desc>
    <rect x="14" y="38" width="104" height="188" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="60" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">研发补贴</text>
    <text x="26" y="82" font-size="9.5" fill="var(--muted)" font-family="inherit">降低前期成本</text>
    <text x="26" y="102" font-size="9.5" fill="var(--muted)" font-family="inherit">需检查附加性</text>
    <text x="26" y="122" font-size="9.5" fill="var(--muted)" font-family="inherit">行政成本</text>
    <text x="26" y="142" font-size="9.5" fill="var(--muted)" font-family="inherit">可能重复投入</text>
    <text x="26" y="162" font-size="9.5" fill="var(--muted)" font-family="inherit">适合基础外溢</text>
    <rect x="126" y="38" width="104" height="188" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="138" y="60" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">专利</text>
    <text x="138" y="82" font-size="9.5" fill="var(--muted)" font-family="inherit">提高私人回收</text>
    <text x="138" y="102" font-size="9.5" fill="var(--muted)" font-family="inherit">公开换保护</text>
    <text x="138" y="122" font-size="9.5" fill="var(--muted)" font-family="inherit">期限与范围</text>
    <text x="138" y="142" font-size="9.5" fill="var(--muted)" font-family="inherit">后续许可成本</text>
    <text x="138" y="162" font-size="9.5" fill="var(--muted)" font-family="inherit">适合可编码发明</text>
    <rect x="238" y="38" width="104" height="188" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="250" y="60" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">公共研究</text>
    <text x="250" y="82" font-size="9.5" fill="var(--muted)" font-family="inherit">直接生产知识</text>
    <text x="250" y="102" font-size="9.5" fill="var(--muted)" font-family="inherit">不以专利为先</text>
    <text x="250" y="122" font-size="9.5" fill="var(--muted)" font-family="inherit">依赖扩散渠道</text>
    <text x="250" y="142" font-size="9.5" fill="var(--muted)" font-family="inherit">预算长期性</text>
    <text x="250" y="162" font-size="9.5" fill="var(--muted)" font-family="inherit">适合基础科学</text>
    <rect x="350" y="38" width="96" height="188" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="362" y="60" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">平台规则</text>
    <text x="362" y="82" font-size="9.5" fill="var(--muted)" font-family="inherit">网络效应</text>
    <text x="362" y="102" font-size="9.5" fill="var(--muted)" font-family="inherit">数据与转换成本</text>
    <text x="362" y="122" font-size="9.5" fill="var(--muted)" font-family="inherit">多归属</text>
    <text x="362" y="142" font-size="9.5" fill="var(--muted)" font-family="inherit">进入与互操作</text>
    <text x="362" y="162" font-size="9.5" fill="var(--muted)" font-family="inherit">适合数字生态</text>
    <rect x="14" y="246" width="432" height="54" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="270" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">同一个目标：让社会收益更接近私人决策</text>
    <text x="28" y="289" font-size="10" fill="var(--muted)" font-family="inherit">工具不同，副作用不同：补贴有财政成本，专利有许可成本，平台规则有执行成本。</text>
  </svg>
  <figcaption>图 3：研发补贴、专利、公共研究与平台规则的对比。四种工具都能改变创新激励，但分别带来财政成本、许可成本、扩散依赖和进入监管成本；教学对比表，不是政策排序。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-rd-boundary-title fig-rd-boundary-desc" viewBox="0 0 460 340" width="100%">
    <title id="fig-rd-boundary-title">创新政策的六个适用边界</title>
    <desc id="fig-rd-boundary-desc">检查外溢识别、补贴附加性、知识产权宽度、平台竞争、数据与技能互补、评估滞后；任一项改变，补贴或专利的效果都会变。教学边界清单。</desc>
    <rect x="14" y="34" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="58" font-size="10.3" fill="var(--text)" font-family="inherit">1. 外溢能识别吗？基础研究与定制应用的收益率不同</text>
    <rect x="14" y="80" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="104" font-size="10.3" fill="var(--text)" font-family="inherit">2. 补贴有附加性吗？只补贴本来不发生的项目才有增量</text>
    <rect x="14" y="126" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="150" font-size="10.3" fill="var(--text)" font-family="inherit">3. 知识产权宽度合适吗？累积创新需要更窄的排他权</text>
    <rect x="14" y="172" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="196" font-size="10.3" fill="var(--text)" font-family="inherit">4. 平台能进入吗？看多归属、转换成本和数据可携带</text>
    <rect x="14" y="218" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="242" font-size="10.3" fill="var(--text)" font-family="inherit">5. 数据与技能跟得上吗？没有互补资产，技术不增产</text>
    <rect x="14" y="264" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="288" font-size="10.3" fill="var(--text)" font-family="inherit">6. 评估有滞后吗？研发、专利和采用都需要多年观察</text>
    <text x="28" y="326" font-size="10" fill="var(--muted)" font-family="inherit">六项共同决定政策效果；单看补贴金额或专利数量会误判。</text>
  </svg>
  <figcaption>图 4：创新政策的六个适用边界。外溢识别、补贴附加性、知识产权宽度、平台竞争、数据与技能、评估滞后都会改变结论；教学边界清单，不是政策建议。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-043-patents-residents-5-zh-t wbf-eco-043-patents-residents-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-043-patents-residents-5-zh-t">居民专利申请量：五国（1985—2024）</title>
<desc id="wbf-eco-043-patents-residents-5-zh-d">世界银行居民专利申请量年度序列，1985—2024 年五国完整年度观测，共 40 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.0 51.7,215.1 61.5,215.0 71.2,214.9 81.0,215.0 90.7,214.8 100.5,214.7 110.2,214.5 119.9,214.3 129.7,214.3 139.4,214.5 149.2,214.3 158.9,214.2 168.7,214.1 178.4,213.9 188.2,213.0 197.9,212.6 207.6,211.6 217.4,210.0 227.1,209.2 236.9,206.5 246.6,203.8 256.4,200.9 266.1,196.9 275.8,193.7 285.6,187.6 295.3,175.9 305.1,164.6 314.8,148.5 324.6,139.4 334.3,123.5 344.1,101.0 353.8,97.2 363.5,83.1 373.3,97.4 383.0,87.7 392.8,79.9 402.5,76.4 412.3,70.9 422.0,56.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,209.4 51.7,209.2 61.5,208.9 71.2,208.3 81.0,207.6 90.7,206.8 100.5,207.1 110.2,206.6 119.9,205.9 129.7,205.2 139.4,203.6 149.2,205.3 158.9,204.1 168.7,202.6 178.4,201.2 188.2,201.0 197.9,199.9 207.6,199.0 217.4,198.1 227.1,197.5 236.9,196.2 246.6,195.0 256.4,193.3 266.1,194.0 275.8,193.7 285.6,191.9 295.3,191.3 305.1,189.5 314.8,187.7 324.6,187.8 334.3,187.4 344.1,186.6 353.8,186.7 363.5,187.4 373.3,186.6 383.0,188.1 392.8,188.6 402.5,189.4 412.3,189.0 422.0,189.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,189.4 51.7,187.9 61.5,185.9 71.2,186.1 81.0,185.3 90.7,183.8 100.5,183.5 110.2,183.3 119.9,183.9 129.7,185.0 139.4,183.6 149.2,183.1 158.9,182.1 168.7,181.3 178.4,181.2 188.2,178.6 197.9,178.7 207.6,180.3 217.4,181.4 227.1,180.4 236.9,180.5 246.6,182.5 256.4,183.7 266.1,184.1 275.8,187.4 285.6,187.9 295.3,188.1 305.1,188.2 314.8,189.6 324.6,190.2 334.3,190.8 344.1,190.7 353.8,190.7 363.5,191.3 373.3,192.1 383.0,193.8 392.8,194.3 402.5,194.6 412.3,193.7 422.0,192.9"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,212.3 51.7,212.3 61.5,212.4 71.2,212.4 81.0,212.4 90.7,212.5 100.5,212.3 110.2,212.2 119.9,212.1 129.7,211.9 139.4,211.8 149.2,211.4 158.9,211.2 168.7,211.0 178.4,210.7 188.2,210.5 197.9,210.7 207.6,210.9 217.4,210.9 227.1,210.8 236.9,210.8 246.6,210.8 256.4,210.9 266.1,210.7 275.8,210.9 285.6,210.9 295.3,210.9 305.1,211.0 314.8,210.9 324.6,210.8 334.3,210.9 344.1,210.8 353.8,210.9 363.5,211.0 373.3,211.0 383.0,211.4 392.8,211.6 402.5,211.9 412.3,211.8 422.0,211.6"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 51.7,215.3 61.5,215.3 71.2,215.3 81.0,215.3 90.7,215.3 100.5,215.3 110.2,215.3 119.9,215.3 129.7,215.3 139.4,215.3 149.2,215.2 158.9,215.2 168.7,215.2 178.4,215.2 188.2,215.2 197.9,215.2 207.6,215.1 217.4,215.1 227.1,215.0 236.9,215.0 246.6,214.9 256.4,214.8 266.1,214.8 275.8,214.7 285.6,214.6 295.3,214.6 305.1,214.5 314.8,214.4 324.6,214.3 334.3,214.2 344.1,214.2 353.8,214.0 363.5,213.9 373.3,213.6 383.0,213.2 392.8,212.9 402.5,211.7 412.3,210.7 422.0,209.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">1805683 件/年</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-132700 件/年</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1985</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：居民专利申请量：五国（1985—2024）。单位：件/年；样本：1985—2024 年5国完整年度序列，共 40 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（IP.PAT.RESD），见来源[13]；可复算数据表：docs/data-verification/wb-eco-043-patents-residents.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-043-researchers-6-zh-t wbf-eco-043-researchers-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-043-researchers-6-zh-t">研发人员密度（每百万人）：五国（1996—2022）</title>
<desc id="wbf-eco-043-researchers-6-zh-d">世界银行每百万人研发人员数，1996—2022 年五国完整年度序列，共 27 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,165.9 56.6,164.1 71.2,161.2 85.8,159.9 100.5,159.8 115.1,159.0 129.7,158.2 144.3,154.6 158.9,157.1 173.5,158.4 188.2,157.7 202.8,158.6 217.4,156.4 232.0,154.1 246.6,158.2 261.2,156.3 275.8,156.6 290.5,155.2 305.1,153.5 319.7,152.9 334.3,153.8 348.9,151.6 363.5,146.3 378.2,145.6 392.8,142.0 407.4,136.2 422.0,135.6"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,173.0 56.6,171.9 71.2,171.6 85.8,167.4 100.5,166.8 115.1,165.5 129.7,165.3 144.3,164.7 158.9,164.4 173.5,164.0 188.2,162.3 202.8,159.5 217.4,156.8 232.0,153.5 246.6,151.0 261.2,148.6 275.8,145.8 290.5,145.3 305.1,146.1 319.7,138.8 334.3,137.3 348.9,133.4 363.5,130.8 378.2,127.5 392.8,127.6 407.4,125.3 422.0,120.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,136.1 56.6,135.2 71.2,131.6 85.8,130.9 100.5,132.7 115.1,132.1 129.7,136.4 144.3,132.5 158.9,132.4 173.5,128.8 188.2,128.3 202.8,128.4 217.4,132.3 232.0,132.5 246.6,132.4 261.2,132.3 275.8,133.6 290.5,131.5 305.1,128.3 319.7,131.0 334.3,130.4 348.9,128.9 363.5,128.5 378.2,127.9 392.8,126.6 407.4,124.1 422.0,123.4"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,183.8 56.6,182.8 71.2,186.9 85.8,184.2 100.5,181.4 115.1,171.2 129.7,169.4 144.3,166.2 158.9,164.6 173.5,156.1 188.2,149.0 202.8,141.2 217.4,136.3 232.0,133.8 246.6,126.9 261.2,118.5 275.8,110.0 290.5,108.9 305.1,101.7 319.7,99.0 334.3,98.4 348.9,91.4 363.5,83.3 378.2,76.1 392.8,71.0 407.4,63.1 422.0,56.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,214.3 56.6,213.8 71.2,215.3 85.8,214.7 100.5,212.5 115.1,211.9 129.7,211.1 144.3,210.4 158.9,209.6 173.5,207.1 188.2,205.8 202.8,203.3 217.4,201.1 232.0,207.0 246.6,206.4 261.2,205.1 275.8,204.1 290.5,203.2 305.1,202.8 319.7,201.8 334.3,200.9 348.9,200.5 363.5,199.0 378.2,196.1 392.8,194.1 407.4,192.6 422.0,189.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">10158 人/百万人</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-334.0 人/百万人</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1996</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2022</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">美国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">德国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">韩国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">中国</text>
</svg>
  <figcaption>图 6：研发人员密度（每百万人）：五国（1996—2022）。单位：人/百万人；样本：1996—2022 年5国完整年度序列，共 27 个年度观测（美国、德国、日本、韩国、中国）；数据来源：World Bank Open Data（SP.POP.SCIE.RD.P6），见来源[14]；可复算数据表：docs/data-verification/wb-eco-043-researchers.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-043-patents-nonresidents-7-zh-t wbf-eco-043-patents-nonresidents-7-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-043-patents-nonresidents-7-zh-t">非居民专利申请量：五国（1985—2024）</title>
<desc id="wbf-eco-043-patents-nonresidents-7-zh-d">世界银行非居民专利申请量年度序列，1985—2024 年五国完整年度观测，共 40 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,214.2 51.7,214.2 61.5,214.4 71.2,214.0 81.0,214.0 90.7,214.3 100.5,214.4 110.2,214.2 119.9,212.7 129.7,212.6 139.4,212.2 149.2,211.0 158.9,210.5 168.7,200.2 178.4,199.8 188.2,203.6 197.9,200.3 207.6,197.0 217.4,193.1 227.1,185.4 236.9,178.1 246.6,174.1 256.4,172.2 266.1,170.7 275.8,175.3 285.6,169.3 295.3,163.3 305.1,160.0 314.8,158.7 324.6,155.4 334.3,152.3 344.1,152.3 353.8,151.2 363.5,145.3 373.3,141.0 383.0,143.3 392.8,140.7 402.5,142.2 412.3,141.8 422.0,141.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,191.6 51.7,189.6 61.5,185.9 71.2,183.4 81.0,179.7 90.7,177.7 100.5,176.0 110.2,172.7 119.9,176.0 129.7,170.5 139.4,166.4 149.2,166.0 158.9,167.8 168.7,167.3 178.4,160.5 188.2,158.0 197.9,148.7 207.6,145.8 217.4,141.6 227.1,133.9 236.9,125.6 246.6,114.8 256.4,109.0 266.1,105.7 275.8,107.1 285.6,99.8 295.3,96.5 305.1,86.5 314.8,82.4 324.6,78.2 334.3,74.9 344.1,71.0 353.8,70.2 363.5,70.9 373.3,63.5 383.0,67.9 392.8,68.0 402.5,63.5 412.3,63.0 422.0,56.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,202.6 51.7,202.0 61.5,201.9 71.2,201.7 81.0,200.2 90.7,199.9 100.5,200.3 110.2,200.1 119.9,200.0 129.7,200.4 139.4,199.8 149.2,198.8 158.9,196.8 168.7,195.9 178.4,194.5 188.2,192.6 197.9,191.2 207.6,191.6 217.4,190.0 227.1,190.1 236.9,188.0 246.6,186.8 256.4,186.2 266.1,187.1 275.8,190.8 285.6,190.2 295.3,190.0 305.1,189.6 314.8,189.2 324.6,187.6 334.3,187.6 344.1,188.5 353.8,188.4 363.5,187.6 373.3,186.3 383.0,187.0 392.8,184.3 402.5,182.4 412.3,182.2 422.0,182.9"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,210.5 51.7,211.1 61.5,211.6 71.2,211.9 81.0,212.0 90.7,212.2 100.5,212.6 110.2,212.8 119.9,213.0 129.7,212.9 139.4,212.5 149.2,211.8 158.9,210.9 168.7,211.2 178.4,211.8 188.2,211.4 197.9,211.3 207.6,211.3 217.4,211.2 227.1,211.2 236.9,210.7 246.6,210.3 256.4,210.1 266.1,210.0 275.8,210.7 285.6,210.5 295.3,210.4 305.1,209.3 314.8,208.8 324.6,207.8 334.3,207.0 344.1,207.0 353.8,206.8 363.5,206.1 373.3,206.4 383.0,206.8 392.8,207.4 402.5,206.8 412.3,206.7 422.0,207.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.2 51.7,215.2 61.5,215.1 71.2,215.2 81.0,215.1 90.7,215.1 100.5,215.2 110.2,215.3 119.9,215.1 129.7,214.8 139.4,213.9 149.2,213.0 158.9,212.4 168.7,213.1 178.4,215.1 188.2,213.3 197.9,212.4 207.6,212.1 217.4,211.9 227.1,209.9 236.9,206.9 246.6,205.2 256.4,202.5 266.1,201.8 275.8,203.4 285.6,201.5 295.3,200.3 305.1,199.9 314.8,200.8 324.6,201.6 334.3,200.5 344.1,201.1 353.8,201.2 363.5,200.2 373.3,200.0 383.0,200.2 392.8,199.4 402.5,197.9 412.3,197.0 422.0,196.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">359357 件/年</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-24282 件/年</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1985</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 7：非居民专利申请量：五国（1985—2024）。单位：件/年；样本：1985—2024 年5国完整年度序列，共 40 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（IP.PAT.NRES），见来源[15]；可复算数据表：docs/data-verification/wb-eco-043-patents-nonresidents.csv。</figcaption>
</figure>

## 常见误解

**“研发投入越多，创新一定越多。”** 投入是条件之一，失败率、外溢、采用成本和互补资产决定产出；投入与专利数不能单独代表创新效果[1][3]。

**“专利越强越好。”** 强保护提高私人回收，也会抬高后续创新的许可成本；累积性行业需要更窄的保护和更顺的许可市场[1]。

**“平台越大越自然垄断。”** 网络效应能形成壁垒，但多归属、转换成本和数据可携带性会削弱壁垒；规模本身不是永久垄断的证明（本文判断）。

### 决策单：研发外溢与私人投资不足、技术扩散的采用阶梯、平台、人工智能与创新政策边界 怎么放进同一张表

这张单子不为《研发、扩散与平台：创新政策的收益与边界》复述定义，而是把“研发外溢与私人投资不足”“技术扩散的采用阶梯”“平台、人工智能与创新政策边界”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，研发外溢与私人投资不足的哪一种变化会让平台、人工智能与创新政策边界改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住研发外溢与私人投资不足的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和技术扩散的采用阶梯的边界在哪里？““研发投入越多，创新一定越多。””这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写技术扩散的采用阶梯与平台、人工智能与创新政策边界的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-043｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-043｜最后写反证。若研发外溢与私人投资不足上升而平台、人工智能与创新政策边界没有按预期变化，可能是技术扩散的采用阶梯被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-043｜再把制度放回来。研发外溢与私人投资不足不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-043｜如果只能保留一行，就保留平台、人工智能与创新政策边界的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-043｜这张单子不是一次性作业。每读到一个新数字，就回到“研发外溢与私人投资不足”或“平台、人工智能与创新政策边界”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-043｜存档时把《研发、扩散与平台：创新政策的收益与边界》的“研发外溢与私人投资不足”与“平台、人工智能与创新政策边界”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-043｜来源怎么用：完整出处见文末来源。这条来自OECD; Eurostat，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 关联

- 与 **ECO-027 产业创新与数字经济** 的关系：母文给创新、竞争政策、知识产权和平台的总框架；本文把研发外溢、扩散阶梯和平台成本结构拆开算。
- 与 **ECO-017 增长与生产率** 的关系：研发和扩散通过生产率进入增长，不能把研发支出直接当成产出。
- 与 **ECO-009 竞争与垄断** 的关系：平台网络效应和专利许可都可能产生市场势力，竞争政策要看进入与替代。
- 与 **FIN-027 保险与养老金** 的关系：养老金和保险资金支持长期研发，但治理与期限匹配决定资金能否真正投向长期项目。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 概念辨别：创新、研发和扩散分别指什么？为什么“发明数量增加”不等于“创新增加”？
2. 计算：研发成本 5,000 万元，私人收益率 10%，社会收益率 16%。外溢缺口是多少？若补贴率为 6%，补贴金额是多少？
3. 适用条件：某平台用用户规模和数据积累形成进入壁垒，但用户可以同时使用多个平台。评估其市场力量时，除规模外还应看哪两项条件？
4. 用 100 字说明“研发、扩散与平台：创新政策的收益与边界”里的核心指标，必须写出分母和单位。
5. 把“研发外溢与私人投资不足”与“技术扩散的采用阶梯”各写成一个可观察变量，并指出二者的时间差。
6. 给“平台、人工智能与创新政策边界”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《研发、扩散与平台：创新政策的收益与边界》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《研发、扩散与平台：创新政策的收益与边界》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《研发、扩散与平台：创新政策的收益与边界》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **图表解读。** 观察图 1“研发外溢如何传导为私人投资不足”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
11. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“研发外溢与私人投资不足”。
12. **来源复核（高阶）。** 在《研发、扩散与平台：创新政策的收益与边界》中，核心来源[1]《Oslo Manual 2018: Guidelines for Collecting, Reporting and Using Data on Innovation…》（OECD Publishing）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 ECO-027 产业创新与数字经济 的关系：母文给创新、竞争政策、知识产权和平台的总框架；本文把研发外溢、扩散阶梯和平台成本结构拆开算。请结合《研发、扩散与平台：创新政策的收益与边界》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 OECD Publishing 的《Oslo Manual 2018: Guidelines for Collecting, Reporting and Using Data on Innovation, 4th Edition》（https://www.oecd.org/en/publications/oslo-manual-2018_9789264304604-en.html，访问日期 2026-11-23），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 ECO-027 产业创新与数字经济 的关系：母文给创新、竞争政策、知识产权和平台的总框架；本文把研发外溢、扩散阶梯和平台成本结构拆开算。结合本文的核心内容：创新（innovation）是显著改进的新产品或新流程，并且已经投放市场或投入使用；只有发明、没有采用和商业化，不算创新[1]。 作答时还应写出边界或反例：外溢必须可识别：基础研究、通用技术的外溢较大，定制化应用的外溢较小；不能把所有研发都当成同一收益率[1]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-043-01"></div>

<div data-photo="PH-ECO-043-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OECD Publishing | 用于核对创新是新或改进的产品/流程并已被投放或使用、创新不同于发明、创新活动与扩散的测量框架；正文不把研发支出等同于创新产出。 |
| [2] OECD Publishing | 用于核对 AI 作为通用技术需要数据、技能和数字化流程等互补投资，生产率收益因企业和行业而异，并涉及竞争、数据与技能政策；正文不引用未核实统计。 |
| [3] National Science Foundation | 用于核对研发、发明、知识转移与创新是分开的测量环节，研发投入与专利数量不能单独代表创新效果；正文不引用具体国别统计。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Air transport, registered carrier departures worldwide”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Coverage: Mathematics Proficiency Level 2, Private schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Coverage: Mathematics Proficiency Level 3, Private schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Coverage: Reading Proficiency Level 2, Private schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Coverage: Reading Proficiency Level 3, Private schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“High-technology exports (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] 世界银行 | 用于展示五国居民创新活动的产出规模；专利申请量受专利制度、补贴与审查周期影响，不等于发明质量或商业化收益。 |
| [14] 世界银行 | 用于展示五国研发人力投入强度的长期差异；研发人员定义按全日制当量或人头统计，各国口径不尽一致，不能直接衡量研发效率。 |
| [15] 世界银行 | 用于展示五国市场对外国技术申请人的吸引力与知识产权跨境布局；非居民申请量受各国专利制度与国际申请渠道影响，不等于技术流入规模。 |

## 来源

1. OECD; Eurostat, *Oslo Manual 2018: Guidelines for Collecting, Reporting and Using Data on Innovation, 4th Edition*. https://www.oecd.org/en/publications/oslo-manual-2018_9789264304604-en.html
2. OECD, *Artificial Intelligence in Society*. https://www.oecd.org/en/publications/artificial-intelligence-in-society_eedfee77-en.html
3. National Science Board; National Center for Science and Engineering Statistics, *The State of U.S. Science and Engineering 2024*. https://ncses.nsf.gov/pubs/nsb20243
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Air transport, registered carrier departures worldwide — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IS.AIR.DPRT>（访问日期：2026-12-19）
8. World Bank. *Coverage: Mathematics Proficiency Level 2, Private schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Math.pl_2.prv>（访问日期：2026-12-19）
9. World Bank. *Coverage: Mathematics Proficiency Level 3, Private schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Math.pl_3.prv>（访问日期：2026-12-19）
10. World Bank. *Coverage: Reading Proficiency Level 2, Private schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Read.pl_2.prv>（访问日期：2026-12-19）
11. World Bank. *Coverage: Reading Proficiency Level 3, Private schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Read.pl_3.prv>（访问日期：2026-12-19）
12. World Bank. *High-technology exports (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TX.VAL.TECH.CD>（访问日期：2026-12-19）
13. World Bank. *World Bank Open Data indicator IP.PAT.RESD: Patent applications, residents*. World Bank. <https://data.worldbank.org/indicator/IP.PAT.RESD>（访问日期：2026-12-21）
14. World Bank. *World Bank Open Data indicator SP.POP.SCIE.RD.P6: Researchers in R&D (per million people)*. World Bank. <https://data.worldbank.org/indicator/SP.POP.SCIE.RD.P6>（访问日期：2026-12-21）
15. World Bank. *World Bank Open Data indicator IP.PAT.NRES: Patent applications, nonresidents*. World Bank. <https://data.worldbank.org/indicator/IP.PAT.NRES>（访问日期：2026-12-21）
