---
lang: zh-CN
title: 卫生经济学：医疗保险、道德风险与健康生产
slug: health-economics-insurance-moral-hazard-health-production
summary: 医疗支出只是健康生产的一个投入；保险把大额账单变成保费，同时改变使用量、风险池和支付方激励。
---

## 问题与范围

**卫生经济学**研究的不是“医院怎么赚钱”，而是健康从哪里来、谁付钱、付给谁、以及这些安排如何改变使用量、成本和健康结果。它把医疗看成健康生产的一部分，而不是健康的全部。教育、收入、环境、行为、遗传和公共卫生都在生产健康，医疗只在其中承担一部分。

本文围绕四个接口展开：健康生产函数、医疗保险与风险池、道德风险与逆向选择、支付方式与成本效果。每个接口都配一个可复算的小账本。文中的数字是教学算例，不对应任何国家的官方统计。

## 健康从哪里来：生产函数而不是支出清单

把健康写成 \(H=f(M, L, E, G, I)\)：\(M\) 是医疗服务，\(L\) 是生活方式，\(E\) 是环境，\(G\) 是遗传与早期条件，\(I\) 是收入与教育。这个写法不是精确方程，而是提醒：同样的医疗支出，在不同生活方式和环境里会产出不同的健康。

医疗投入通常有**边际收益递减**。第一笔钱用于急救、疫苗和基础诊疗，健康回报很高；后面的钱用于边际获益很小的检查或高价药，回报下降。卫生经济学因此不把“花更多钱”自动等同于“更健康”，而是问“下一块钱花在哪里，健康回报最大”。

健康也不等于医疗消费。一个人可以消费很多医疗服务但健康很差，也可以医疗支出不高但健康很好。**健康需求**是对“健康存量”的需求，医疗只是实现健康的一种投入；把两者混为一谈，会让政策只盯着医院账单。

<figure>
  <svg role="img" aria-labelledby="fig-eco-074-zh-1-title fig-eco-074-zh-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-074-zh-1-title">医疗投入的边际健康收益递减</title>
    <desc id="fig-eco-074-zh-1-desc">横轴为医疗投入，纵轴为健康产出；曲线先陡后平，表示边际收益递减。两条虚线分别表示高效率和低效率的健康生产路径。图为结构示意。</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">医疗投入的边际健康收益递减</text>
    <line x1="65" y1="250" x2="430" y2="250" stroke="var(--border)" stroke-width="1"></line>
    <line x1="65" y1="55" x2="65" y2="250" stroke="var(--border)" stroke-width="1"></line>
    <path d="M65,240 C140,190 190,150 240,125 C300,100 360,88 430,82" fill="none" stroke="var(--accent)" stroke-width="2.5"></path>
    <path d="M65,245 C150,225 220,205 290,190 C350,178 395,172 430,168" fill="none" stroke="var(--text)" stroke-width="1.5" stroke-dasharray="5 4" opacity="0.55"></path>
    <text x="72" y="70" font-size="9.5" fill="var(--muted)" font-family="inherit">健康产出</text>
    <text x="430" y="270" font-size="9.5" fill="var(--muted)" text-anchor="end" font-family="inherit">医疗投入</text>
    <text x="320" y="112" font-size="9" fill="var(--accent)" font-family="inherit">高效率路径</text>
    <text x="320" y="190" font-size="9" fill="var(--muted)" font-family="inherit">低效率路径</text>
    <text x="88" y="292" font-size="9" fill="var(--muted)" font-family="inherit">同样一笔投入，在生活方式、环境与可及性更好的群体中产出更高</text>
  </svg>
  <figcaption>图 1：医疗投入的边际健康收益递减机制。曲线先陡后平，说明急救、疫苗和基础诊疗的边际回报高，后续高价服务的边际回报下降；两条虚线表示不同效率的健康生产路径。图为教学机制示意，不是实测曲线。</figcaption>
</figure>

## 保险如何把账单变成保费

保险的核心是**风险池**（risk pool）：把许多人的不确定大额支出集中起来，按可预测的平均成本收费。最简单的保费是：

\[
\text{保费}=\text{预期赔付}+\text{管理成本}+\text{风险加成}
\]

假设 1,000 人，每人一年住院概率 20%，一次平均账单 6,000 元。预期赔付为 \(1{,}000\times0.2\times6{,}000=1{,}200{,}000\) 元，人均 1,200 元。若管理成本是保费的 8%，风险加成 3%，保费约为 \(1{,}200/(1-0.08-0.03)\approx1{,}319\) 元；若按成本加成写成 \(1{,}200\times1.11\approx1{,}332\) 元。两种算法的差别来自分母口径，报保费时必须写清楚。

风险池越大，平均赔付越稳定，因为个体事件的波动被更多人参摊。但风险池不是免费的：它需要核保、理赔、信息系统和资本。**规模经济**能降低人均管理成本，**风险选择**却会把低风险者挤出池子，二者方向相反。

保险改变了价格。病人看到的是自付额、共付率和封顶线，而不是完整账单。这个“价格”通常低于医疗的真实机会成本，使用量因此上升。上升的部分中，有些是真正必要的服务，有些是低价值服务；政策要做的不是把使用量一刀切压回去，而是把高价值服务留在低价层、把低价值服务放到更贵的层。

## 道德风险：价格变零之后

**道德风险**（moral hazard）指参保后行为或使用量发生变化。它有两种：事后道德风险是“已经生病后多使用”，事前道德风险是“参保后少预防”。两者都不是道德指责，而是激励结构的结果。

设想门诊一次真实成本 500 元，原来自付 20%（100 元），一年 200 次就诊。保险把自付降到 0 后，就诊次数增加 8%，到 216 次。增加 16 次的总成本是 8,000 元，其中保险支付 8,000 元，病人支付 0。若其中一半是低价值就诊，福利损失不仅是 8,000 元，还包括排队时间和过度用药的风险。

但道德风险不等于“全是浪费”。有些增加是原本被价格挡住、实际很有价值的服务；有些是保险让慢性病患者按时复诊，避免了更贵的急诊。判断是否值得，要看增加的边际健康收益与边际成本，而不是看使用量本身。

共付率是常用工具，但不是越高压得越好。共付率过高，病人会连必需的药也停掉，最后以更贵的并发症回到系统。**价值导向保险**（value-based insurance design）的思路是：高价值服务低自付，低价值服务高自付，而不是对所有服务用同一个共付率。

<figure>
  <svg role="img" aria-labelledby="fig-eco-074-zh-2-title fig-eco-074-zh-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-074-zh-2-title">保险降低自付后的使用量变化</title>
    <desc id="fig-eco-074-zh-2-desc">横轴为门诊次数，纵轴为每次自付价格；自付从 100 元降到 0 元，使用量从 200 次升到 216 次，阴影表示保险多支付的部分。数字为教学算例。</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">保险降低自付后的使用量变化</text>
    <line x1="70" y1="245" x2="420" y2="245" stroke="var(--border)" stroke-width="1"></line>
    <line x1="70" y1="60" x2="70" y2="245" stroke="var(--border)" stroke-width="1"></line>
    <line x1="95" y1="155" x2="365" y2="90" stroke="var(--accent)" stroke-width="2"></line>
    <line x1="95" y1="135" x2="95" y2="175" stroke="var(--muted)" stroke-width="1"></line>
    <line x1="95" y1="155" x2="365" y2="155" stroke="var(--border)" stroke-width="1" stroke-dasharray="4 4"></line>
    <line x1="365" y1="90" x2="365" y2="155" stroke="var(--border)" stroke-width="1" stroke-dasharray="4 4"></line>
    <rect x="95" y="155" width="270" height="12" fill="var(--accent)" opacity="0.15"></rect>
    <text x="70" y="160" font-size="9.5" fill="var(--muted)" text-anchor="end" font-family="inherit">100</text>
    <text x="70" y="95" font-size="9.5" fill="var(--muted)" text-anchor="end" font-family="inherit">500</text>
    <text x="95" y="270" font-size="9.5" fill="var(--muted)" text-anchor="middle" font-family="inherit">200</text>
    <text x="365" y="270" font-size="9.5" fill="var(--muted)" text-anchor="middle" font-family="inherit">216</text>
    <text x="230" y="288" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">门诊次数</text>
    <text x="82" y="75" font-size="9.5" fill="var(--muted)" font-family="inherit">每次价格</text>
    <text x="240" y="120" font-size="9" fill="var(--accent)" font-family="inherit">需求曲线</text>
    <text x="185" y="182" font-size="9" fill="var(--muted)" font-family="inherit">保险多支付的 16 次</text>
  </svg>
  <figcaption>图 2：保险降低自付后的使用量变化。每次真实成本 500 元，自付从 100 元降到 0 元，门诊从 200 次升到 216 次；保险多支付 16 次的成本。数字为教学算例，弹性不是实测值。</figcaption>
</figure>

## 逆向选择：低风险者为什么先走

**逆向选择**（adverse selection）发生在保险人无法观察个体风险、只能按平均风险收费时。低风险者觉得自己“吃亏”，退出；高风险者留下，平均成本上升，保费再涨，低风险者再退出。这个循环叫**死亡螺旋**。

假设 1,000 人：800 人年预期赔付 800 元，200 人年预期赔付 4,000 元。平均成本是 \(800\times800+200\times4{,}000=1{,}440{,}000\)，人均 1,440 元。若保费按平均成本定为 1,500 元，低风险者认为比自己预期成本高 700 元，可能退出；若 400 名低风险者退出，剩下 600 人，平均成本升到 \(400\times800+200\times4{,}000=2{,}000\) 元/人，保费还得涨。

解决逆向选择的方法有：强制参保、按收入补贴、风险调整（按年龄、疾病史给保险人补偿）、开放注册期和标准化产品。每种方法都有代价：强制参保限制选择，风险调整需要可信的诊断数据，补贴需要财政来源。没有一种方法能同时做到“人人可负担、自由选择、保险人不受风险选择影响”。

<figure>
  <svg role="img" aria-labelledby="fig-eco-074-zh-3-title fig-eco-074-zh-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-074-zh-3-title">逆向选择下的保费螺旋</title>
    <desc id="fig-eco-074-zh-3-desc">三根柱形分别表示初始 1000 人风险池的人均成本 1440 元、低风险者退出后 600 人风险池的人均成本 2000 元、以及继续退出后的压力；数字为教学算例。</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">逆向选择下的保费螺旋</text>
    <line x1="60" y1="235" x2="430" y2="235" stroke="var(--border)" stroke-width="1"></line>
    <rect x="95" y="120" width="55" height="115" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="205" y="75" width="55" height="160" fill="var(--accent)" opacity="0.55"></rect>
    <rect x="315" y="40" width="55" height="195" fill="var(--accent)" opacity="0.3"></rect>
    <text x="122" y="110" font-size="9.5" fill="var(--text)" text-anchor="middle" font-family="inherit">1,440</text>
    <text x="232" y="65" font-size="9.5" fill="var(--text)" text-anchor="middle" font-family="inherit">2,000</text>
    <text x="342" y="30" font-size="9.5" fill="var(--text)" text-anchor="middle" font-family="inherit">更高</text>
    <text x="122" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">1,000 人</text>
    <text x="232" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">600 人</text>
    <text x="342" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">继续退出</text>
    <text x="60" y="285" font-size="9" fill="var(--muted)" font-family="inherit">人均成本上升，低风险者更愿意退出，形成螺旋</text>
  </svg>
  <figcaption>图 3：逆向选择机制的保费螺旋。初始 1,000 人风险池人均成本 1,440 元；400 名低风险者退出后，600 人风险池人均成本升到 2,000 元。数字为教学算例，实际风险调整还取决于年龄、疾病史和补贴设计。</figcaption>
</figure>

## 支付方式：谁承担激励，谁承担风险

**按项目付费**（fee-for-service）给每个服务定价，提供者多做项目就多收入，容易推高数量。**按病种付费**（DRG）给一次住院打包定价，提供者有动力控制住院日和耗材，但可能把服务推到门诊或分解住院。**按人头付费**（capitation）给每个人固定年费，提供者有动力控制总量，但可能少提供服务、挑选轻病人。

没有一种支付方式同时最优。支付方式本质上是把**成本风险**和**质量责任**分配给不同主体：按项目把风险留给支付方，按人头把风险留给提供者，按病种把风险留给医院。好的设计通常要组合：基础人头费 + 质量指标 + 风险调整 + 对高价值服务的额外支付。

供给者诱导需求（supplier-induced demand）是另一个接口：当医生既做决定又收费时，可能出现“建议你做更多检查”的激励。它不是所有医生都如此，而是支付规则会系统性地放大某些行为。治理工具包括临床路径、同行评审、公开质量数据和按价值付费。

## 成本效果：ICER 与 QALY

**成本效果分析**比较两种方案的成本与健康产出。增量成本效果比（ICER）是：

\[
\text{ICER}=\frac{C_1-C_0}{E_1-E_0}
\]

\(C\) 是成本，\(E\) 是健康产出，常用 QALY（质量调整生命年）。假设新药每名患者多花 30,000 元，平均多获得 0.4 个 QALY，则 ICER 为 \(30000/0.4=75000\) 元/QALY。若支付方阈值是 80,000 元/QALY，这个方案在阈值内；若阈值是 50,000 元/QALY，则不在。

ICER 不是“值不值得”的唯一答案。它没有回答预算影响：即使每 QALY 便宜，若覆盖 100 万人，总支出也可能压垮预算。它也没有回答分配：QALY 对高龄、残障和终末期患者的权重是否公平，需要单独讨论。**成本效果**回答“效率”，**预算影响**回答“可负担”，**公平**回答“谁受益”，三本账要分开算。

<figure>
  <svg role="img" aria-labelledby="fig-eco-074-zh-4-title fig-eco-074-zh-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-074-zh-4-title">成本效果平面与支付阈值</title>
    <desc id="fig-eco-074-zh-4-desc">横轴为增量 QALY，纵轴为增量成本；新药位于右上象限，增量成本 30000 元、增量 QALY 0.4，斜线为 80000 元/QALY 阈值。数字为教学算例。</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">成本效果平面与支付阈值</text>
    <line x1="75" y1="235" x2="420" y2="235" stroke="var(--border)" stroke-width="1"></line>
    <line x1="230" y1="55" x2="230" y2="235" stroke="var(--border)" stroke-width="1"></line>
    <line x1="230" y1="235" x2="400" y2="78" stroke="var(--accent)" stroke-width="1.5" stroke-dasharray="4 4"></line>
    <circle cx="325" cy="110" r="7" fill="var(--accent)"></circle>
    <text x="338" y="108" font-size="9.5" fill="var(--text)" font-family="inherit">新药</text>
    <text x="338" y="124" font-size="8.5" fill="var(--muted)" font-family="inherit">30,000 元 / 0.4 QALY</text>
    <text x="245" y="62" font-size="9" fill="var(--muted)" font-family="inherit">增量成本</text>
    <text x="418" y="255" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">增量 QALY</text>
    <text x="292" y="88" font-size="8.5" fill="var(--accent)" font-family="inherit">80,000 元/QALY</text>
    <text x="90" y="285" font-size="9" fill="var(--muted)" font-family="inherit">右上：多花钱、多健康；斜率决定是否低于阈值</text>
  </svg>
  <figcaption>图 4：成本效果平面。新药每名患者多花 30,000 元、多获得 0.4 个 QALY，对应 ICER 75,000 元/QALY；虚线为 80,000 元/QALY 的支付阈值。数字为教学算例，阈值由支付方设定。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-healthexp-5-zh-t wbf-eco-074-healthexp-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-healthexp-5-zh-t">经常性卫生支出占 GDP 比重（2004—2023）</title>
<desc id="wbf-eco-074-healthexp-5-zh-d">世界银行经常性卫生支出占 GDP 比重年度序列；2004—2023 年五国完整年度观测，共 20 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,98.9 62.0,98.6 82.0,97.2 102.0,95.0 122.0,91.9 142.0,81.3 162.0,81.4 182.0,82.0 202.0,82.2 222.0,84.0 242.0,82.0 262.0,79.2 282.0,76.1 302.0,76.7 322.0,78.0 342.0,77.7 362.0,56.7 382.0,69.1 402.0,77.8 422.0,76.1"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,147.6 62.0,146.2 82.0,147.8 102.0,149.1 122.0,147.0 142.0,137.0 162.0,138.5 182.0,141.8 202.0,141.0 222.0,139.4 242.0,139.2 262.0,137.5 282.0,137.0 302.0,136.2 322.0,134.8 342.0,132.2 362.0,121.1 382.0,118.4 402.0,121.3 422.0,128.8"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,173.6 62.0,172.3 82.0,172.0 102.0,171.0 122.0,167.7 142.0,158.4 162.0,157.3 182.0,142.2 202.0,140.2 222.0,140.2 242.0,139.6 262.0,139.4 282.0,140.3 302.0,140.4 322.0,139.5 342.0,137.0 362.0,131.9 382.0,125.2 402.0,122.6 422.0,139.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,165.2 62.0,164.6 82.0,162.9 102.0,160.6 122.0,157.7 142.0,149.1 162.0,149.6 182.0,149.5 202.0,148.5 222.0,147.5 242.0,147.6 262.0,148.0 282.0,148.7 302.0,150.5 322.0,149.5 342.0,147.6 362.0,125.0 382.0,125.2 402.0,135.7 422.0,136.8"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,208.8 62.0,210.0 82.0,212.4 102.0,215.3 122.0,213.0 142.0,208.3 162.0,209.6 182.0,208.4 202.0,206.0 222.0,204.4 242.0,203.8 262.0,202.1 282.0,201.8 302.0,200.9 322.0,199.9 342.0,197.8 362.0,195.2 382.0,197.9 402.0,191.2 422.0,190.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">19.7 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">2.4 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2004</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">美国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">德国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">英国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">中国</text>
</svg>
  <figcaption>图 5：经常性卫生支出占 GDP 比重（2004—2023）。单位：% GDP；样本：2004—2023 年5国完整年度序列，共 20 个年度观测（美国、德国、日本、英国、中国）；数据来源：World Bank Open Data（SH.XPD.CHEX.GD.ZS），见来源[13]；可复算数据表：docs/data-verification/wb-eco-074-healthexp.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-oop-share-6-zh-t wbf-eco-074-oop-share-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-oop-share-6-zh-t">个人自付卫生支出占比：五国（2000—2023）</title>
<desc id="wbf-eco-074-oop-share-6-zh-d">世界银行个人自付卫生支出占经常性卫生支出比重，2000—2023 年五国完整年度序列，共 24 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,91.3 58.5,81.2 75.0,84.6 91.6,89.9 108.1,94.7 124.6,97.4 141.1,101.6 157.7,113.2 174.2,122.9 190.7,132.6 207.2,139.2 223.7,140.5 240.3,143.1 256.8,145.7 273.3,149.7 289.8,153.3 306.3,151.3 322.9,151.0 339.4,151.7 355.9,153.0 372.4,154.1 389.0,155.1 405.5,161.9 422.0,160.6"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,202.8 58.5,204.5 75.0,204.8 91.6,205.2 108.1,205.6 124.6,205.8 141.1,206.4 157.7,206.6 174.2,207.2 190.7,208.9 207.2,209.6 223.7,209.7 240.3,209.7 256.8,209.8 273.3,210.6 289.8,211.1 306.3,211.5 322.9,212.1 339.4,212.2 355.9,212.2 372.4,215.3 389.0,213.7 405.5,213.1 422.0,213.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,200.8 58.5,201.2 75.0,200.7 91.6,198.4 108.1,199.2 124.6,201.4 141.1,199.6 157.7,201.8 174.2,202.5 190.7,202.7 207.2,204.2 223.7,207.8 240.3,208.1 256.8,208.8 273.3,208.4 289.8,208.2 306.3,208.4 322.9,208.9 339.4,208.1 355.9,208.3 372.4,211.6 389.0,213.5 405.5,212.6 422.0,209.9"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,211.0 58.5,211.1 75.0,210.4 91.6,209.9 108.1,206.8 124.6,206.7 141.1,205.8 157.7,206.2 174.2,206.9 190.7,207.4 207.2,207.3 223.7,207.3 240.3,206.8 256.8,208.8 273.3,209.7 289.8,209.7 306.3,210.1 322.9,210.5 339.4,210.1 355.9,209.6 372.4,212.2 389.0,212.1 405.5,214.4 422.0,212.9"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,62.6 58.5,56.7 75.0,58.5 91.6,58.4 108.1,60.7 124.6,59.1 141.1,61.3 157.7,64.8 174.2,69.0 190.7,74.9 207.2,78.8 223.7,86.1 240.3,84.2 256.8,69.2 273.3,74.3 289.8,80.1 306.3,83.7 322.9,103.7 339.4,108.4 355.9,111.4 372.4,117.6 389.0,128.5 405.5,129.9 422.0,131.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">79.2 % 经常性卫生支出</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">4.9 % 经常性卫生支出</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：个人自付卫生支出占比：五国（2000—2023）。单位：% 经常性卫生支出；样本：2000—2023 年5国完整年度序列，共 24 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SH.XPD.OOPC.CH.ZS），见来源[14]；可复算数据表：docs/data-verification/wb-eco-074-oop-share.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-health-exp-pc-7-zh-t wbf-eco-074-health-exp-pc-7-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-health-exp-pc-7-zh-t">人均经常性卫生支出：五国（2000—2023）</title>
<desc id="wbf-eco-074-health-exp-pc-7-zh-d">世界银行人均经常性卫生支出（现价美元），2000—2023 年五国完整年度序列，共 24 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.0 58.5,215.0 75.0,214.9 91.6,214.9 108.1,214.8 124.6,214.7 141.1,214.6 157.7,214.4 174.2,214.0 190.7,213.6 207.2,213.3 223.7,212.7 240.3,212.2 256.8,211.6 273.3,211.3 289.8,210.9 306.3,210.8 322.9,210.3 339.4,209.6 355.9,209.2 372.4,208.7 389.0,207.6 405.5,206.6 422.0,206.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,161.9 58.5,157.7 75.0,152.7 91.6,147.9 108.1,143.9 124.6,139.7 141.1,135.3 157.7,131.2 174.2,128.7 190.7,125.8 207.2,123.1 223.7,121.0 240.3,118.1 256.8,116.4 273.3,111.8 289.8,107.1 306.3,103.1 322.9,99.7 339.4,95.5 355.9,91.1 372.4,78.2 389.0,73.1 405.5,67.1 422.0,56.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,183.1 58.5,186.2 75.0,187.1 91.6,184.3 108.1,181.5 124.6,181.4 141.1,182.9 157.7,182.7 174.2,177.5 190.7,171.9 207.2,167.5 223.7,155.4 240.3,153.8 256.8,164.2 273.3,166.9 289.8,171.3 306.3,166.1 322.9,166.8 339.4,165.2 355.9,163.3 372.4,161.5 389.0,158.4 405.5,166.0 422.0,172.6"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,188.0 58.5,188.0 75.0,185.4 91.6,178.5 108.1,174.9 124.6,173.7 141.1,172.1 157.7,166.5 174.2,160.7 190.7,160.6 207.2,161.4 223.7,156.4 240.3,159.6 256.8,155.6 273.3,153.2 289.8,161.2 306.3,159.8 322.9,156.1 339.4,151.0 355.9,151.3 372.4,145.9 389.0,137.1 405.5,142.1 422.0,140.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 58.5,215.3 75.0,215.3 91.6,215.3 108.1,215.2 124.6,215.2 141.1,215.2 157.7,215.1 174.2,215.1 190.7,215.1 207.2,215.0 223.7,215.0 240.3,215.0 256.8,214.9 273.3,214.9 289.8,214.8 306.3,214.8 322.9,214.9 339.4,214.9 355.9,214.8 372.4,214.8 389.0,214.6 405.5,214.6 422.0,214.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">14550 美元/人</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-1058 美元/人</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 7：人均经常性卫生支出：五国（2000—2023）。单位：美元/人；样本：2000—2023 年5国完整年度序列，共 24 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SH.XPD.CHEX.PC.CD），见来源[15]；可复算数据表：docs/data-verification/wb-eco-074-health-exp-pc.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-hospital-beds-8-zh-t wbf-eco-074-hospital-beds-8-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-hospital-beds-8-zh-t">医院床位数：五国（2000—2021）</title>
<desc id="wbf-eco-074-hospital-beds-8-zh-d">世界银行每千人医院床位数，2000—2021 年五国完整年度序列，共 22 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,213.9 60.1,214.1 78.2,213.6 96.3,213.4 114.4,212.5 132.5,211.9 150.6,211.1 168.7,210.1 186.8,208.4 204.9,206.5 223.0,204.2 241.0,201.6 259.1,197.7 277.2,194.3 295.3,191.3 313.4,188.3 331.5,185.5 349.6,182.1 367.7,178.9 385.8,176.1 403.9,174.0 422.0,171.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,192.3 60.1,192.5 78.2,193.4 96.3,194.2 114.4,195.1 132.5,195.8 150.6,196.1 168.7,196.6 186.8,196.8 204.9,197.4 223.0,197.8 241.0,198.9 259.1,199.4 277.2,199.9 295.3,200.8 313.4,201.2 331.5,201.6 349.6,200.6 367.7,201.1 385.8,201.6 403.9,201.7 422.0,201.8"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,56.7 60.1,57.7 78.2,59.6 96.3,61.7 114.4,62.6 132.5,64.1 150.6,65.3 168.7,66.5 186.8,68.5 204.9,69.7 223.0,70.9 241.0,72.5 259.1,73.1 277.2,73.7 295.3,74.8 313.4,75.1 331.5,75.9 349.6,76.8 367.7,77.8 385.8,79.5 403.9,81.5 422.0,81.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,123.5 60.1,124.7 78.2,126.4 96.3,128.0 114.4,130.1 132.5,131.4 150.6,133.1 168.7,133.5 186.8,133.8 204.9,133.5 223.0,133.5 241.0,133.7 259.1,134.1 277.2,134.7 295.3,135.3 313.4,136.5 331.5,137.3 349.6,138.1 367.7,138.3 385.8,139.2 403.9,140.4 422.0,141.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,208.8 60.1,209.2 78.2,209.7 96.3,210.1 114.4,210.5 132.5,210.9 150.6,211.3 168.7,211.7 186.8,211.9 204.9,212.3 223.0,212.6 241.0,212.9 259.1,213.2 277.2,213.5 295.3,213.7 313.4,214.0 331.5,214.2 349.6,214.5 367.7,214.7 385.8,214.9 403.9,215.1 422.0,215.3"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">15.7 张/千人</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">0.5 张/千人</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2021</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 8：医院床位数：五国（2000—2021）。单位：张/千人；样本：2000—2021 年5国完整年度序列，共 22 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SH.MED.BEDS.ZS），见来源[16]；可复算数据表：docs/data-verification/wb-eco-074-hospital-beds.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-physicians-9-zh-t wbf-eco-074-physicians-9-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-physicians-9-zh-t">医生密度：五国（1991—2022）</title>
<desc id="wbf-eco-074-physicians-9-zh-d">世界银行每千人医生数，1991—2022 年五国完整年度序列，共 32 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,202.0 54.3,200.4 66.5,198.5 78.8,196.9 91.0,195.5 103.3,194.5 115.5,194.1 127.8,192.8 140.1,191.7 152.3,190.6 164.6,189.5 176.8,188.9 189.1,188.2 201.4,187.7 213.6,187.3 225.9,186.1 238.1,184.7 250.4,183.5 262.6,181.8 274.9,179.7 287.2,177.7 299.4,176.1 311.7,174.0 323.9,172.4 336.2,171.7 348.5,170.7 360.7,169.4 373.0,168.0 385.2,166.1 397.5,164.6 409.7,163.3 422.0,162.6"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,193.4 54.3,192.3 66.5,191.8 78.8,191.0 91.0,190.6 103.3,190.1 115.5,189.7 127.8,189.4 140.1,189.5 152.3,189.2 164.6,188.5 176.8,188.0 189.1,187.7 201.4,187.3 213.6,187.3 225.9,187.4 238.1,187.8 250.4,187.9 262.6,188.9 274.9,188.8 287.2,193.6 299.4,193.3 311.7,192.9 323.9,192.7 336.2,192.3 348.5,192.0 360.7,191.6 373.0,191.7 385.2,191.0 397.5,190.8 409.7,190.6 422.0,190.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,139.2 54.3,137.4 66.5,136.4 78.8,135.1 91.0,179.6 103.3,177.0 115.5,174.9 127.8,173.3 140.1,172.3 152.3,187.0 164.6,185.7 176.8,56.7 189.1,183.1 201.4,181.7 213.6,181.2 225.9,181.3 238.1,179.8 250.4,180.1 262.6,180.1 274.9,179.6 287.2,178.0 299.4,178.5 311.7,177.2 323.9,176.8 336.2,177.7 348.5,175.2 360.7,174.4 373.0,174.6 385.2,173.8 397.5,175.0 409.7,172.9 422.0,170.2"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,171.4 54.3,171.6 66.5,170.5 78.8,169.5 91.0,168.1 103.3,202.5 115.5,199.9 127.8,198.7 140.1,196.0 152.3,194.2 164.6,194.0 176.8,194.1 189.1,192.0 201.4,187.1 213.6,184.9 225.9,183.1 238.1,184.5 250.4,184.9 262.6,183.7 274.9,180.1 287.2,178.5 299.4,178.7 311.7,179.0 323.9,179.2 336.2,178.2 348.5,178.7 360.7,177.6 373.0,174.4 385.2,166.1 397.5,162.3 409.7,164.3 422.0,167.9"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,214.6 54.3,214.2 66.5,213.4 78.8,212.1 91.0,211.1 103.3,210.3 115.5,210.1 127.8,210.7 140.1,212.1 152.3,213.5 164.6,212.5 176.8,211.7 189.1,208.8 201.4,212.0 213.6,215.3 225.9,214.4 238.1,214.1 250.4,214.7 262.6,214.5 274.9,214.3 287.2,213.9 299.4,213.5 311.7,213.4 323.9,212.0 336.2,211.5 348.5,209.7 360.7,210.5 373.0,210.9 385.2,190.2 397.5,189.7 409.7,187.2 422.0,187.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">9.9 人/千人</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">1.6 人/千人</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1991</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2022</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">德国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">法国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">意大利</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">西班牙</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">波兰</text>
</svg>
  <figcaption>图 9：医生密度：五国（1991—2022）。单位：人/千人；样本：1991—2022 年5国完整年度序列，共 32 个年度观测（德国、法国、意大利、西班牙、波兰）；数据来源：World Bank Open Data（SH.MED.PHYS.ZS），见来源[17]；可复算数据表：docs/data-verification/wb-eco-074-physicians.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-under5-mortality-10-zh-t wbf-eco-074-under5-mortality-10-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-under5-mortality-10-zh-t">五岁以下儿童死亡率：五国（1969—2024）</title>
<desc id="wbf-eco-074-under5-mortality-10-zh-d">世界银行五岁以下儿童死亡率（每千活产），1969—2024 年五国完整年度序列，共 56 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,129.9 48.9,134.3 55.8,138.5 62.7,142.6 69.6,146.7 76.5,150.8 83.5,154.8 90.4,158.6 97.3,162.3 104.2,165.5 111.1,168.4 118.0,170.8 124.9,172.8 131.8,174.5 138.7,175.6 145.6,176.5 152.5,177.0 159.5,177.3 166.4,177.3 173.3,177.3 180.2,177.3 187.1,177.5 194.0,177.9 200.9,178.6 207.8,179.6 214.7,180.7 221.6,182.1 228.5,183.5 235.5,184.9 242.4,186.5 249.3,188.2 256.2,190.0 263.1,191.9 270.0,193.9 276.9,195.8 283.8,197.7 290.7,199.4 297.6,200.9 304.5,202.2 311.5,203.4 318.4,204.4 325.3,205.5 332.2,206.3 339.1,207.1 346.0,207.8 352.9,208.5 359.8,209.2 366.7,209.7 373.6,210.2 380.5,210.7 387.5,211.2 394.4,211.5 401.3,211.9 408.2,212.2 415.1,212.6 422.0,212.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,199.3 48.9,199.9 55.8,200.5 62.7,201.2 69.6,201.9 76.5,202.5 83.5,203.2 90.4,203.9 97.3,204.4 104.2,205.0 111.1,205.6 118.0,206.0 124.9,206.4 131.8,206.8 138.7,207.2 145.6,207.5 152.5,207.7 159.5,207.9 166.4,208.1 173.3,208.3 180.2,208.5 187.1,208.8 194.0,209.0 200.9,209.3 207.8,209.6 214.7,209.8 221.6,210.1 228.5,210.3 235.5,210.5 242.4,210.7 249.3,210.7 256.2,210.9 263.1,211.0 270.0,211.0 276.9,211.1 283.8,211.1 290.7,211.2 297.6,211.2 304.5,211.4 311.5,211.5 318.4,211.5 325.3,211.7 332.2,211.8 339.1,211.9 346.0,212.0 352.9,212.1 359.8,212.1 366.7,212.1 373.6,212.2 380.5,212.3 387.5,212.3 394.4,212.3 401.3,212.3 408.2,212.3 415.1,212.3 422.0,212.3"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,203.4 48.9,204.2 55.8,204.9 62.7,205.5 69.6,206.1 76.5,206.7 83.5,207.3 90.4,207.8 97.3,208.4 104.2,208.9 111.1,209.3 118.0,209.8 124.9,210.2 131.8,210.6 138.7,211.0 145.6,211.2 152.5,211.5 159.5,211.8 166.4,212.1 173.3,212.2 180.2,212.4 187.1,212.4 194.0,212.5 200.9,212.6 207.8,212.7 214.7,212.7 221.6,212.9 228.5,213.0 235.5,213.2 242.4,213.4 249.3,213.6 256.2,213.8 263.1,213.9 270.0,214.1 276.9,214.1 283.8,214.2 290.7,214.3 297.6,214.4 304.5,214.5 311.5,214.6 318.4,214.6 325.3,214.6 332.2,214.6 339.1,214.8 346.0,214.9 352.9,214.9 359.8,215.0 366.7,215.1 373.6,215.2 380.5,215.2 387.5,215.2 394.4,215.3 401.3,215.3 408.2,215.3 415.1,215.3 422.0,215.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,197.6 48.9,198.2 55.8,198.7 62.7,199.4 69.6,200.0 76.5,200.8 83.5,201.7 90.4,202.6 97.3,203.6 104.2,204.4 111.1,205.3 118.0,206.0 124.9,206.7 131.8,207.3 138.7,207.8 145.6,208.4 152.5,208.9 159.5,209.3 166.4,209.6 173.3,210.1 180.2,210.4 187.1,210.8 194.0,211.2 200.9,211.5 207.8,211.8 214.7,212.1 221.6,212.3 228.5,212.5 235.5,212.7 242.4,212.9 249.3,213.0 256.2,213.1 263.1,213.2 270.0,213.3 276.9,213.4 283.8,213.5 290.7,213.6 297.6,213.7 304.5,213.8 311.5,213.8 318.4,213.9 325.3,214.0 332.2,214.1 339.1,214.1 346.0,214.1 352.9,214.1 359.8,214.2 366.7,214.2 373.6,214.3 380.5,214.3 387.5,214.3 394.4,214.3 401.3,214.3 408.2,214.3 415.1,214.3 422.0,214.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,56.7 48.9,58.7 55.8,60.9 62.7,63.3 69.6,66.0 76.5,68.9 83.5,72.2 90.4,75.8 97.3,79.6 104.2,83.6 111.1,87.6 118.0,91.6 124.9,95.5 131.8,99.0 138.7,102.4 145.6,105.5 152.5,108.6 159.5,111.6 166.4,114.5 173.3,117.5 180.2,120.4 187.1,123.3 194.0,125.9 200.9,128.5 207.8,131.0 214.7,133.5 221.6,136.0 228.5,138.6 235.5,141.2 242.4,143.9 249.3,146.6 256.2,149.3 263.1,152.0 270.0,154.6 276.9,157.2 283.8,159.7 290.7,162.2 297.6,164.6 304.5,167.0 311.5,169.4 318.4,171.9 325.3,174.2 332.2,176.4 339.1,178.7 346.0,180.8 352.9,182.8 359.8,184.8 366.7,186.6 373.6,188.3 380.5,189.8 387.5,191.3 394.4,192.7 401.3,194.0 408.2,195.3 415.1,196.4 422.0,197.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">234.3 每千活产</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-14.8 每千活产</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1969</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 10：五岁以下儿童死亡率：五国（1969—2024）。单位：每千活产；样本：1969—2024 年5国完整年度序列，共 56 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SH.DYN.MORT），见来源[18]；可复算数据表：docs/data-verification/wb-eco-074-under5-mortality.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-dpt-immunisation-11-zh-t wbf-eco-074-dpt-immunisation-11-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-dpt-immunisation-11-zh-t">百白破疫苗接种率：五国（1983—2024）</title>
<desc id="wbf-eco-074-dpt-immunisation-11-zh-d">世界银行百白破疫苗（DPT）接种率，1983—2024 年五国完整年度序列，共 42 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,133.2 51.3,105.2 60.5,95.9 69.8,95.9 79.1,101.5 88.3,64.2 97.6,64.2 106.9,60.4 116.1,66.0 125.4,71.6 134.7,77.2 144.0,82.8 153.2,92.1 162.5,86.5 171.8,84.7 181.0,84.7 190.3,82.8 199.6,82.8 208.8,80.9 218.1,80.9 227.4,80.9 236.6,79.1 245.9,79.1 255.2,67.9 264.4,67.9 273.7,60.4 283.0,56.7 292.2,56.7 301.5,56.7 310.8,56.7 320.0,56.7 329.3,56.7 338.6,56.7 347.9,56.7 357.1,56.7 366.4,56.7 375.7,56.7 384.9,56.7 394.2,56.7 403.5,56.7 412.7,62.3 422.0,60.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,60.4 51.3,60.4 60.5,62.3 69.8,60.4 79.1,60.4 88.3,60.4 97.6,66.0 106.9,73.5 116.1,80.9 125.4,86.5 134.7,77.2 144.0,66.0 153.2,64.2 162.5,64.2 171.8,62.3 181.0,62.3 190.3,62.3 199.6,66.0 208.8,66.0 218.1,66.0 227.4,62.3 236.6,62.3 245.9,62.3 255.2,62.3 264.4,62.3 273.7,62.3 283.0,64.2 292.2,64.2 301.5,62.3 310.8,66.0 320.0,66.0 329.3,64.2 338.6,64.2 347.9,64.2 357.1,66.0 366.4,66.0 375.7,66.0 384.9,67.9 394.2,66.0 403.5,66.0 412.7,66.0 422.0,66.0"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,92.1 51.3,88.4 60.5,86.5 69.8,84.7 79.1,82.8 88.3,80.9 97.6,79.1 106.9,73.5 116.1,69.8 125.4,79.1 134.7,82.8 144.0,92.1 153.2,103.3 162.5,56.7 171.8,110.8 181.0,101.5 190.3,92.1 199.6,82.8 208.8,64.2 218.1,62.3 227.4,60.4 236.6,56.7 245.9,58.6 255.2,58.6 264.4,58.6 273.7,58.6 283.0,60.4 292.2,60.4 301.5,60.4 310.8,60.4 320.0,62.3 329.3,62.3 338.6,62.3 347.9,56.7 357.1,56.7 366.4,58.6 375.7,58.6 384.9,62.3 394.2,56.7 403.5,56.7 412.7,58.6 422.0,56.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,67.9 51.3,66.0 60.5,92.1 69.8,73.5 79.1,92.1 88.3,92.1 97.6,92.1 106.9,92.1 116.1,92.1 125.4,82.8 134.7,125.7 144.0,105.2 153.2,95.9 162.5,84.7 171.8,79.1 181.0,75.4 190.3,60.4 199.6,73.5 208.8,67.9 218.1,67.9 227.4,60.4 236.6,62.3 245.9,62.3 255.2,62.3 264.4,62.3 273.7,62.3 283.0,62.3 292.2,62.3 301.5,64.2 310.8,64.2 320.0,67.9 329.3,67.9 338.6,67.9 347.9,71.6 357.1,71.6 366.4,71.6 375.7,71.6 384.9,71.6 394.2,69.8 403.5,75.4 412.7,75.4 422.0,75.4"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 51.3,211.6 60.5,207.8 69.8,204.1 79.1,185.5 88.3,166.8 97.6,148.1 106.9,110.8 116.1,135.1 125.4,136.9 134.7,127.6 144.0,116.4 153.2,108.9 162.5,118.3 171.8,125.7 181.0,127.6 190.3,131.3 199.6,133.2 208.8,131.3 218.1,131.3 227.4,127.6 236.6,123.9 245.9,120.1 255.2,120.1 264.4,122.0 273.7,110.8 283.0,103.3 292.2,94.0 301.5,88.4 310.8,88.4 320.0,86.5 329.3,82.8 338.6,79.1 347.9,77.2 357.1,75.4 366.4,73.5 375.7,71.6 384.9,82.8 394.2,82.8 403.5,67.9 412.7,71.6 422.0,66.0"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">105.8 % 12—23 月龄儿童</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">7.2 % 12—23 月龄儿童</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1983</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 11：百白破疫苗接种率：五国（1983—2024）。单位：% 12—23 月龄儿童；样本：1983—2024 年5国完整年度序列，共 42 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SH.IMM.IDPT），见来源[19]；可复算数据表：docs/data-verification/wb-eco-074-dpt-immunisation.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-govt-health-share-12-zh-t wbf-eco-074-govt-health-share-12-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-govt-health-share-12-zh-t">政府卫生支出占经常性卫生支出比重：五国（2000—2023）</title>
<desc id="wbf-eco-074-govt-health-share-12-zh-d">世界银行国内一般政府卫生支出占经常性卫生支出比重，2000—2023 年五国完整年度序列，共 24 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,206.0 58.5,203.8 75.0,198.1 91.6,191.2 108.1,186.8 124.6,181.0 141.1,175.5 157.7,166.4 174.2,153.7 190.7,142.3 207.2,136.5 223.7,132.3 240.3,127.6 256.8,124.6 273.3,121.4 289.8,117.3 306.3,122.1 322.9,125.4 339.4,126.0 355.9,127.0 372.4,130.0 389.0,131.5 405.5,123.1 422.0,124.4"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,154.0 58.5,151.8 75.0,152.1 91.6,152.6 108.1,151.6 124.6,151.4 141.1,149.5 157.7,149.4 174.2,146.8 190.7,144.2 207.2,143.3 223.7,142.9 240.3,143.6 256.8,142.1 273.3,139.1 289.8,137.7 306.3,138.0 322.9,138.0 339.4,137.2 355.9,136.4 372.4,124.8 389.0,128.3 405.5,128.9 422.0,131.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,70.2 58.5,69.0 75.0,69.5 91.6,71.3 108.1,70.6 124.6,68.5 141.1,70.5 157.7,68.3 174.2,68.5 190.7,68.2 207.2,66.8 223.7,62.6 240.3,62.1 256.8,61.3 273.3,61.7 289.8,61.8 306.3,61.9 322.9,61.4 339.4,62.5 355.9,62.0 372.4,58.7 389.0,56.7 405.5,57.3 422.0,60.0"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,74.8 58.5,74.8 75.0,75.6 91.6,76.4 108.1,80.1 124.6,80.6 141.1,81.5 157.7,81.6 174.2,81.3 190.7,80.5 207.2,80.4 223.7,81.0 240.3,81.0 256.8,78.8 273.3,77.3 289.8,77.3 306.3,76.4 322.9,75.6 339.4,76.2 355.9,76.2 372.4,73.1 389.0,72.3 405.5,70.1 422.0,73.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,209.0 58.5,213.2 75.0,214.9 91.6,213.6 108.1,215.3 124.6,210.3 141.1,209.4 157.7,208.5 174.2,204.5 190.7,197.6 207.2,196.2 223.7,190.0 240.3,192.1 256.8,203.5 273.3,202.1 289.8,197.5 306.3,194.7 322.9,180.5 339.4,177.4 355.9,175.6 372.4,172.9 389.0,163.2 405.5,163.2 422.0,166.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">91.7 % 经常性卫生支出</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">12.5 % 经常性卫生支出</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 12：政府卫生支出占经常性卫生支出比重：五国（2000—2023）。单位：% 经常性卫生支出；样本：2000—2023 年5国完整年度序列，共 24 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SH.XPD.GHED.CH.ZS），见来源[20]；可复算数据表：docs/data-verification/wb-eco-074-govt-health-share.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-074-maternal-mortality-13-zh-t wbf-eco-074-maternal-mortality-13-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-074-maternal-mortality-13-zh-t">孕产妇死亡率：五国（1985—2023）</title>
<desc id="wbf-eco-074-maternal-mortality-13-zh-d">世界银行孕产妇死亡率模拟估计（每 10 万活产），1985—2023 年五国完整年度序列，共 39 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,185.8 52.0,187.0 62.0,188.4 72.0,189.9 82.0,190.9 92.0,191.3 102.0,193.8 112.0,195.2 122.0,196.7 132.0,197.6 142.0,198.8 152.0,199.8 162.0,200.8 172.0,201.5 182.0,202.0 192.0,202.5 202.0,203.4 212.0,203.9 222.0,204.7 232.0,205.1 242.0,205.9 252.0,206.4 262.0,206.8 272.0,206.8 282.0,207.6 292.0,207.8 302.0,208.0 312.0,208.3 322.0,208.8 332.0,209.3 342.0,209.7 352.0,210.0 362.0,210.2 372.0,210.7 382.0,211.0 392.0,211.2 402.0,211.0 412.0,211.7 422.0,212.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,213.4 52.0,213.4 62.0,213.4 72.0,213.1 82.0,213.1 92.0,213.1 102.0,213.1 112.0,213.4 122.0,213.1 132.0,213.4 142.0,213.1 152.0,213.4 162.0,213.4 172.0,213.4 182.0,213.1 192.0,213.1 202.0,212.9 212.0,212.9 222.0,212.9 232.0,212.9 242.0,212.9 252.0,212.9 262.0,212.9 272.0,212.6 282.0,212.4 292.0,212.4 302.0,212.4 312.0,212.2 322.0,212.2 332.0,211.9 342.0,211.9 352.0,211.7 362.0,211.7 372.0,211.7 382.0,211.7 392.0,210.7 402.0,208.5 412.0,211.2 422.0,211.9"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,211.4 52.0,211.7 62.0,211.9 72.0,212.2 82.0,212.4 92.0,212.6 102.0,212.9 112.0,212.9 122.0,213.1 132.0,213.4 142.0,213.4 152.0,213.4 162.0,213.6 172.0,213.6 182.0,213.9 192.0,213.9 202.0,214.1 212.0,214.1 222.0,214.1 232.0,214.3 242.0,214.3 252.0,214.3 262.0,214.6 272.0,214.6 282.0,214.6 292.0,214.6 302.0,214.6 312.0,214.6 322.0,214.8 332.0,214.8 342.0,214.8 352.0,214.8 362.0,214.8 372.0,214.8 382.0,214.8 392.0,215.1 402.0,215.1 412.0,214.8 422.0,215.3"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,212.6 52.0,212.6 62.0,212.9 72.0,212.9 82.0,213.1 92.0,213.1 102.0,213.4 112.0,213.6 122.0,213.9 132.0,213.9 142.0,214.1 152.0,214.1 162.0,214.1 172.0,214.3 182.0,214.3 192.0,214.3 202.0,214.6 212.0,214.6 222.0,214.6 232.0,214.6 242.0,214.6 252.0,214.6 262.0,214.8 272.0,214.6 282.0,214.6 292.0,214.8 302.0,214.8 312.0,214.8 322.0,214.8 332.0,214.8 342.0,214.8 352.0,215.1 362.0,215.1 372.0,215.1 382.0,215.1 392.0,215.1 402.0,215.1 412.0,215.1 422.0,215.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,56.7 52.0,64.9 62.0,72.7 72.0,79.9 82.0,85.7 92.0,91.1 102.0,95.4 112.0,99.3 122.0,102.9 132.0,106.8 142.0,110.2 152.0,113.8 162.0,117.5 172.0,120.9 182.0,124.5 192.0,128.4 202.0,131.5 212.0,136.1 222.0,140.2 232.0,144.4 242.0,149.0 252.0,153.6 262.0,157.9 272.0,162.0 282.0,166.4 292.0,170.5 302.0,174.1 312.0,177.3 322.0,180.2 332.0,182.9 342.0,184.8 352.0,186.7 362.0,188.7 372.0,190.1 382.0,191.6 392.0,191.6 402.0,178.5 412.0,194.2 422.0,196.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">710.4 每 10 万活产</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-49.4 每 10 万活产</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1985</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2023</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 13：孕产妇死亡率：五国（1985—2023）。单位：每 10 万活产；样本：1985—2023 年5国完整年度序列，共 39 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SH.STA.MMRT），见来源[21]；可复算数据表：docs/data-verification/wb-eco-074-maternal-mortality.csv。</figcaption>
</figure>

## 数值算例：保险、使用量与成本效果

把前面的数字放在一张账上：

| 项目 | 基线 | 参保后 | 变化 |
| --- | ---: | ---: | ---: |
| 门诊次数 | 200 | 216 | +16 |
| 每次真实成本 | 500 | 500 | 0 |
| 总成本 | 100,000 | 108,000 | +8,000 |
| 病人自付 | 20,000 | 0 | −20,000 |
| 保险支付 | 80,000 | 108,000 | +28,000 |

这张账说明：病人自付下降 20,000 元，保险支付上升 28,000 元，系统总成本上升 8,000 元。差额来自使用量增加。若把共付率从 20% 调到 10%，使用量会增加但不到零自付的水平；具体弹性要用本地数据估计，不能直接套用本文的 8%。

成本效果账则是另一张表：

| 方案 | 成本 | QALY | 增量成本 | 增量 QALY | ICER |
| --- | ---: | ---: | ---: | ---: | ---: |
| 标准治疗 | 50,000 | 1.0 | — | — | — |
| 新药 | 80,000 | 1.4 | 30,000 | 0.4 | 75,000 |

两张表不能混在一起读。第一张回答“保险如何改变使用量和支付”，第二张回答“多花的钱换多少健康”。政策决策要同时看两张表，再加预算和公平。

## 边界与反例

第一，**医疗不是健康的全部**。把健康结果全部归因于医疗支出，会忽略教育、环境、行为和高收入国家的社会条件。第二，**道德风险不全是浪费**。保险提高了必要服务的使用，也可能减少预防；要区分边际价值。第三，**QALY 不是唯一尺度**。不同人群对健康状态的 valuation 不同，QALY 的权重和贴现率会改变排序。第四，**保险覆盖不等于服务可及**。即使有保险，排队、距离、语言和自付仍可能阻止使用。第五，**跨国比较要小心**。价格、诊疗习惯和统计口径不同，不能把“美国花得多”直接推成“美国一定效率低”。

## 一页清单

1. 先问健康从哪里来，不要只问医疗花多少。
2. 保费要拆成预期赔付、管理成本、风险加成，写清分母。
3. 保险改变价格，价格改变使用量；用边际价值判断，不用使用量判断。
4. 逆向选择看风险池结构，不只看保费高低。
5. 支付方式是把风险分配给谁；没有单一最优。
6. 成本效果看 ICER，预算影响看总支出，公平看受益分布。
7. 任何跨国数字先核对购买力、口径和年份。

## 口径表：六个不能混的字段

| 字段 | 含义 | 常见错法 |
| --- | --- | --- |
| 医疗支出 | 购买医疗服务的钱 | 当成健康的全部投入 |
| 健康产出 | 死亡率、患病率、QALY | 用支出来代替结果 |
| 保费 | 参保人支付的费用 | 与预期赔付混为一谈 |
| 共付率 | 病人自付占价格的比例 | 与封顶线、免赔额混用 |
| ICER | 增量成本/增量健康 | 与预算影响混为一谈 |
| 风险池 | 共同分摊风险的人群 | 假设人人风险相同 |

## 常见误读

**误读一：保险越全，健康越好。** 保险降低自付、提高可及，但也会改变使用结构；覆盖范围、共付设计和供给能力决定结果。

**误读二：道德风险等于病人不理性。** 它是价格和合约的结果；同样的制度会让人多使用低价值服务，也会让人少做预防。

**误读三：按人头付费就能控费。** 它把风险给提供者，可能带来少服务、挑病人和转诊；需要质量指标和风险调整。

**误读四：ICER 低就一定该覆盖。** 还要看预算、公平、可及性和实施成本；效率不等于可负担。

**误读五：QALY 是客观数字。** QALY 依赖健康状态效用值、贴现率和人群权重，都是可争议的选择。

## 练习

1. 用 1,000 人、20% 住院率、平均账单 6,000 元，重算保费；若管理成本降到 5%，保费变成多少？
2. 若共付率从 20% 降到 0，门诊从 200 次增到 216 次，计算总成本、保险支付和病人自付的变化。
3. 在逆向选择算例中，若 300 名低风险者退出，剩下人群的平均成本是多少？
4. 比较按项目、按病种、按人头三种支付方式，各写一个质量风险和一个成本风险。
5. 新药成本 30,000 元、增量 QALY 0.4，ICER 是多少？若阈值 50,000，是否覆盖？
6. 若新药覆盖 10 万人，预算影响是多少？与 ICER 的结论是否可能相反？
7. 解释事前道德风险与事后道德风险的区别，各举一个医疗例子。
8. 为什么“保险覆盖”不等于“服务可及”？列出三个非价格障碍。
9. 用健康生产函数解释：为什么同样的医疗支出在不同教育水平人群中产出不同。
10. 写一条给支付方的建议，必须同时包含共付设计、支付方式和成本效果三项。
11. 结合《卫生经济学：医疗保险、道德风险与健康生产》：**图表解读。** 观察图 1“图示”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
12. **反事实演算。** 从《卫生经济学：医疗保险、道德风险与健康生产》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
13. **来源复核（高阶）。** 在《卫生经济学：医疗保险、道德风险与健康生产》中，核心来源[1]《Universal health coverage (UHC)》（WHO）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：先修：ECO-010 经济学导论：稀缺、选择与机会成本。请结合《卫生经济学：医疗保险、道德风险与健康生产》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 WHO 的《Universal health coverage (UHC)》（https://www.who.int/news-room/fact-sheets/detail/universal-health-coverage-(uhc)，访问日期 2026-11-26），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：先修：ECO-010 经济学导论：稀缺、选择与机会成本。结合本文的核心内容：医疗支出只是健康生产的一个投入；保险把大额账单变成保费，同时改变使用量、风险池和支付方激励。 作答时还应写出边界或反例：医疗支出只是健康生产的一个投入；保险把大额账单变成保费，同时改变使用量、风险池和支付方激励。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

- 先修：ECO-010 经济学导论：稀缺、选择与机会成本
- 延伸：ECO-069 2020 财政刺激的跨国乘数
- 延伸：ECO-073 AI 任务替代：生产率、租金与分配
- 延伸：FIN-061 气候风险与保险缺口：巨灾债券、再保险与公共后备

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-074-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] WHO | 用于核对全民健康覆盖、服务可及与财务保护的定义。 |
| [2] CMS | 用于核对美国国民医疗支出的规模、构成与增长口径。 |
| [3] OECD | 用于核对跨国医疗支出、可及性与健康结果的比较口径。 |
| [4] Peterson-KFF Health System Tracker | 用于核对美国医疗支出随时间变化的图表与口径说明。 |
| [5] Commonwealth Fund | 用于核对美国与其他高收入国家在支出、可及性和健康结果的比较。 |
| [6] Econlib, The Concise Encyclopedia of Economics | 作为同模块（ECO-M20）的背景延伸来源，用于对照相关制度、统计口径或术语背景；不用于支持本文新增的具体数字或因果结论。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Adequacy of social insurance programs (% of total welfare of beneficiary households)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“110600:HEALTH - HHC (Category)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“9080000:ACTUAL HEALTH”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Land under fonio production (hectares)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Land under millet production (hectares)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Cereal production (metric tons)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] 世界银行 | 用于展示五国卫生支出规模的长期差异；支出占比不反映健康结果、保障覆盖或道德风险程度。 |
| [14] 世界银行 | 用于展示五国医疗保障覆盖下个人直接支付的比例；自付比例高意味着家庭面临更大的医疗支出风险，但该指标不区分必要治疗与自选服务。 |
| [15] 世界银行 | 用于展示五国人均卫生投入的长期差距；现价美元受汇率与价格水平影响，高支出不直接等于更好的健康结果。 |
| [16] 世界银行 | 用于展示五国医院住院资源的长期水平；床位数反映投入端的供给能力，不衡量床位使用效率、护理质量或可及性。 |
| [17] 世界银行 | 用于展示五国执业医生密度的长期变化；医生数按执业注册口径统计，不反映地区分布、专科结构或医生工作时间。 |
| [18] 世界银行 | 用于展示五国健康结果的长期改善；儿童死亡率对基础医疗、营养与公共卫生敏感，但不代表成人疾病负担或医疗支出效率。 |
| [19] 世界银行 | 用于展示五国基础公共卫生服务覆盖的长期水平；接种率来自行政报告或调查估计，不反映疫苗效力、及时性或以其他疫苗接种情况。 |
| [20] 世界银行 | 用于展示五国医疗保障中公共筹资的比重；政府支出份额高不等于个人自付低，因为私人保险与自费支出也在分母之内。 |
| [21] 世界银行 | 用于展示五国孕产妇健康的长期变化；该序列是模拟估计值，受登记完整性、生育年龄结构与产科服务可及性影响。 |

## 来源

1. World Health Organization. *Universal health coverage (UHC)*. <https://www.who.int/news-room/fact-sheets/detail/universal-health-coverage-(uhc)>（访问日期：2026-11-26）
2. Centers for Medicare & Medicaid Services. *National Health Expenditure Data: NHE Fact Sheet*. <https://www.cms.gov/data-research/statistics-trends-and-reports/national-health-expenditure-data/nhe-fact-sheet>（访问日期：2026-11-26）
3. OECD. *Health at a Glance 2023*. <https://www.oecd.org/en/publications/health-at-a-glance-2023_7a7e8a4e-en.html>（访问日期：2026-11-26）
4. Peterson-KFF Health System Tracker. *How has U.S. spending on healthcare changed over time?* <https://www.healthsystemtracker.org/chart-collection/u-s-spending-healthcare-changed-time/>（访问日期：2026-11-26）
5. Commonwealth Fund. *U.S. Health Care from a Global Perspective, 2022*. <https://www.commonwealthfund.org/publications/issue-briefs/2023/jan/us-health-care-global-perspective-2022>（访问日期：2026-11-26）
6. Sendhil Mullainathan and Richard H. Thaler. *Behavioral Economics*. Econlib, The Concise Encyclopedia of Economics. <https://www.econlib.org/library/Enc/BehavioralEconomics.html>（访问日期：2026-10-30）
7. World Bank. *Adequacy of social insurance programs (% of total welfare of beneficiary households) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/per_si_allsi.adq_pop_tot>（访问日期：2026-12-19）
8. World Bank. *110600:HEALTH - HHC (Category) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110600>（访问日期：2026-12-19）
9. World Bank. *9080000:ACTUAL HEALTH — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9080000>（访问日期：2026-12-19）
10. World Bank. *Land under fonio production (hectares) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.LND.FNO.HA>（访问日期：2026-12-19）
11. World Bank. *Land under millet production (hectares) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.LND.MLT.HA>（访问日期：2026-12-19）
12. World Bank. *Cereal production (metric tons) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.PRD.CREL.MT>（访问日期：2026-12-19）
13. World Bank. *World Bank Open Data indicator SH.XPD.CHEX.GD.ZS: Current health expenditure (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.CHEX.GD.ZS>（访问日期：2026-12-21）
14. World Bank. *World Bank Open Data indicator SH.XPD.OOPC.CH.ZS: Out-of-pocket expenditure (% of current health expenditure)*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.OOPC.CH.ZS>（访问日期：2026-12-21）
15. World Bank. *World Bank Open Data indicator SH.XPD.CHEX.PC.CD: Current health expenditure per capita (current US$)*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.CHEX.PC.CD>（访问日期：2026-12-21）
16. World Bank. *World Bank Open Data indicator SH.MED.BEDS.ZS: Hospital beds (per 1,000 people)*. World Bank. <https://data.worldbank.org/indicator/SH.MED.BEDS.ZS>（访问日期：2026-12-21）
17. World Bank. *World Bank Open Data indicator SH.MED.PHYS.ZS: Physicians (per 1,000 people)*. World Bank. <https://data.worldbank.org/indicator/SH.MED.PHYS.ZS>（访问日期：2026-12-21）
18. World Bank. *World Bank Open Data indicator SH.DYN.MORT: Mortality rate, under-5 (per 1,000 live births)*. World Bank. <https://data.worldbank.org/indicator/SH.DYN.MORT>（访问日期：2026-12-21）
19. World Bank. *World Bank Open Data indicator SH.IMM.IDPT: Immunization, DPT (% of children ages 12-23 months)*. World Bank. <https://data.worldbank.org/indicator/SH.IMM.IDPT>（访问日期：2026-12-21）
20. World Bank. *World Bank Open Data indicator SH.XPD.GHED.CH.ZS: Domestic general government health expenditure (% of current health expenditure)*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.GHED.CH.ZS>（访问日期：2026-12-21）
21. World Bank. *World Bank Open Data indicator SH.STA.MMRT: Maternal mortality ratio (modeled estimate, per 100,000 live births)*. World Bank. <https://data.worldbank.org/indicator/SH.STA.MMRT>（访问日期：2026-12-21）
