---
lang: zh-CN
title: 城市土地与通勤：空间均衡的价格账
slug: land-commuting-housing-spatial-equilibrium
summary: >-
  城市空间由三笔账共同定价：靠近就业中心带来的便利、通勤与拥挤的成本、以及住房供给对价格的响应。把地租梯度、通勤成本和供给弹性放在一起，才能解释为什么同样的城市增长有时表现为更高房价，有时表现为更长通勤和更低密度。
---


## 定义

**城市空间均衡**（spatial equilibrium）指在一个城市内部，家庭与企业通过选择区位、住房面积和通勤方式，使不同地点的净效用大致相等：靠近就业中心的地方地租更高，远离中心的地方通勤成本更高，二者相互抵消。**地租梯度**（rent gradient）是单位土地价格随距中心距离变化的速度；**通勤成本**（commuting cost）包括货币支出、时间和拥挤带来的不适；**住房供给弹性**（housing supply elasticity）衡量价格变化能带来多少新增住房[1][2]。

本文不讨论“城市应该多大”这类规范问题，而是拆解一个可计算的价格账：可达性如何资本化进地租，通勤成本如何限制城市半径，住房供给和土地管制如何决定新增人口是落在价格上还是落在空间上。城乡划分标准在各国并不一致，比较城市人口占比前要先核对定义[3]。

## 直觉

想象一个只有单一就业中心的城市。住在中心的人走路通勤，但房租高；住在外围的人房租低，但每天要花更多时间和车费。若外围足够便宜，家庭愿意搬出去；若通勤太贵，家庭宁愿付高租金留在中心。家庭的选择把“省下的房租”和“多付的通勤”拉到一个平衡点，这个平衡点决定了城市半径和地租曲线。

城市人口增加时，同样的土地要容纳更多家庭。若住房可以快速建起来，新增需求主要变成更多住房，价格涨得有限；若土地和建设受限，新增需求主要变成更高地租和更激烈的竞价。于是，同样的城市增长，可能在一个地方表现为“房价上涨”，在另一个地方表现为“向外扩张 + 通勤变长”。这不是道德问题，而是供给条件不同。

## 正式表达

在单中心、通勤成本随距离线性增加的简化下，地租可以写成：

\[
R(d)=R_0-gd
\]

其中 \(R_0\) 是中心地租，\(g\) 是每公里地租下降速度，\(d\) 是距中心距离。若城市边缘地租为 \(R_{\text{edge}}\)，城市半径由下式决定：

\[
d^*=\frac{R_0-R_{\text{edge}}}{g}
\]

家庭住在外围时，每日往返通勤的货币与时间成本为：

\[
C(d)=2cd
\]

其中 \(c\) 是每公里单程成本，乘 2 表示往返。更完整的写法还要加上时间价值 \(vT(d)\)，其中 \(T(d)\) 是单程通勤时间，\(v\) 是每小时时间价值。把两部分合起来，家庭的净区位成本是：

\[
\text{NetCost}(d)=R(d)h+2cd+2vT(d)
\]

其中 \(h\) 是住房面积。不同地点的净成本趋于相等，是空间均衡的核心含义。

住房供给对价格的反应可以写成：

\[
\frac{\Delta H}{H}=\varepsilon_s\frac{\Delta P}{P}
\]

其中 \(\varepsilon_s\) 是住房供给弹性。需求增加 \(\Delta H_d\) 时，若 \(\varepsilon_s\) 很小，价格必须大幅上升才能带来少量新增供给；若 \(\varepsilon_s\) 较大，价格上升较少就能带来较多新增住房。

道路拥挤可以用平均通行时间随车辆数上升的线性近似表示：

\[
T(N)=t_0+\kappa N
\]

其中 \(t_0\) 是自由流时间，\(\kappa\) 是每增加一辆车带来的平均延误，\(N\) 是道路上的车辆数。若每辆车的进入提高了其他人的通行时间，边际社会成本会高于平均成本；这正是拥堵外部性，也是拥堵收费的理论依据（本文推导）。

## 适用条件

1. 单中心模型假定大多数就业集中在中心；多中心、郊区就业和远程办公会改变通勤方向与地租梯度（本文判断）。
2. 地租梯度只在土地市场可交易、产权可执行时成立；若土地供给由行政分配，价格信号会被配给规则替代[1]。
3. 通勤成本不只是车费：时间可靠性、换乘、步行安全和拥挤不适都应计入；只算油费会低估实际成本[2]。
4. 住房供给弹性受土地供应、容积率、建设周期、基础设施和社区反对影响；同一城市不同街区也可能不同[2]。
5. 交通投资会改变可达性，从而改变地租和迁移；新建道路在短期内可能诱发更多驾车出行，不能只按“减少拥堵”评估（本文判断）。
6. 空间均衡不保证分配公平：低收入家庭可能被迫承担更长通勤或更差住房，效率改善不等于公平改善[1][2]。

## 例子与计算

假设一座教学城市：中心地租 \(R_0=4{,}000\) 元/平方米，边缘地租 \(R_{\text{edge}}=500\) 元/平方米，地租梯度 \(g=350\) 元/公里。城市半径为：

\[
d^*=\frac{4{,}000-500}{350}=10\text{ 公里}
\]

一个 50 平方米的住房，中心土地价值为 \(4{,}000\times50=200{,}000\) 元，边缘为 \(500\times50=25{,}000\) 元，差额 175,000 元（仅为土地价值，不含建筑与区位品质）。

通勤方面，设单程每公里成本 2 元，10 公里往返的货币成本为 \(2\times2\times10=40\) 元/日；若单程 30 分钟、时间价值 40 元/小时，往返时间成本为 \(2\times0.5\times40=40\) 元/日，合计 80 元/日。以上为教学假设，不是某一城市的实际通勤统计。

住房供给方面，设城市现有 10,000 户，需求增加 5%，即新增 500 户需求。若供给弹性 \(\varepsilon_s=0.5\)，价格需要上升 10% 才能带来 5% 的新增供给；若 \(\varepsilon_s=0.2\)，价格需要上升 25%：

| 供给弹性 | 需求增量 | 需要的价格涨幅 | 新增住房 |
| --- | ---: | ---: | ---: |
| 0.5 | 5% | 10% | 5% |
| 0.2 | 5% | 25% | 5% |

拥堵方面，设自由流单程 20 分钟，每增加 1 辆车平均延误 0.0008 分钟。30,000 辆车时单程约 44 分钟，50,000 辆车时约 60 分钟；车辆越多，平均通勤时间越长，但每辆车只承担自己的时间，不承担它给别人增加的延误（本文按线性拥堵函数计算）。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-spatial-mech-title fig-spatial-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-spatial-mech-title">地租梯度与通勤成本的机制链</title>
    <desc id="fig-spatial-mech-desc">就业中心吸引家庭靠近，中心地租上升；向外围移动地租下降但通勤成本上升；两者在空间均衡处相抵，城市半径由中心与边缘地租差除以地租梯度决定。教学机制图。</desc>
    <rect x="14" y="44" width="132" height="78" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="68" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">就业中心</text>
    <text x="26" y="90" font-size="10" fill="var(--muted)" font-family="inherit">岗位与便利集中</text>
    <text x="26" y="108" font-size="10" fill="var(--muted)" font-family="inherit">家庭愿意靠近</text>
    <rect x="164" y="44" width="132" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="68" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">地租上升</text>
    <text x="176" y="90" font-size="10" fill="var(--muted)" font-family="inherit">中心 4,000 元/平方米</text>
    <text x="176" y="108" font-size="10" fill="var(--muted)" font-family="inherit">外围 500 元/平方米</text>
    <rect x="314" y="44" width="132" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="326" y="68" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">通勤成本上升</text>
    <text x="326" y="90" font-size="10" fill="var(--muted)" font-family="inherit">距离越远，车费与时间越多</text>
    <text x="326" y="108" font-size="10" fill="var(--muted)" font-family="inherit">外围家庭承担更多</text>
    <line x1="146" y1="83" x2="164" y2="83" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="83" x2="314" y2="83" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="148" width="432" height="54" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="172" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">空间均衡：净区位成本趋于相等</text>
    <text x="28" y="192" font-size="10" fill="var(--muted)" font-family="inherit">省下的地租 = 多付的通勤 + 时间成本；家庭在两者之间选择区位。</text>
    <rect x="14" y="220" width="432" height="54" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="28" y="244" font-size="10.5" fill="var(--text)" font-family="inherit">城市半径：中心与边缘地租差 ÷ 地租梯度</text>
    <text x="28" y="264" font-size="10" fill="var(--muted)" font-family="inherit">(4,000 − 500) ÷ 350 = 10 公里；教学假设，不是城市统计。</text>
  </svg>
  <figcaption>图 1：地租梯度与通勤成本的机制链。就业中心推高中心地租，向外围移动地租下降但通勤成本上升；两者在空间均衡处相抵，城市半径由地租差除以梯度决定。教学机制图，数字为假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-spatial-example-title fig-spatial-example-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-spatial-example-title">住房供给弹性算例</title>
    <desc id="fig-spatial-example-desc">10,000 户城市新增 5% 需求即 500 户；供给弹性 0.5 时价格上升 10%，弹性 0.2 时价格上升 25%，但都只带来 5% 的新增住房。单位为户、百分比，教学算例。</desc>
    <rect x="14" y="40" width="432" height="42" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="66" font-size="10.5" fill="var(--text)" font-family="inherit">起点：10,000 户；需求增加 5% = 500 户</text>
    <rect x="14" y="96" width="204" height="122" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="120" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">高供给弹性 ε = 0.5</text>
    <text x="28" y="144" font-size="10" fill="var(--muted)" font-family="inherit">价格 +10%</text>
    <text x="28" y="164" font-size="10" fill="var(--muted)" font-family="inherit">新增住房 5% = 500 户</text>
    <text x="28" y="184" font-size="10" fill="var(--muted)" font-family="inherit">更多供给吸收需求</text>
    <rect x="242" y="96" width="204" height="122" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="120" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">低供给弹性 ε = 0.2</text>
    <text x="256" y="144" font-size="10" fill="var(--muted)" font-family="inherit">价格 +25%</text>
    <text x="256" y="164" font-size="10" fill="var(--muted)" font-family="inherit">新增住房仍是 5% = 500 户</text>
    <text x="256" y="184" font-size="10" fill="var(--muted)" font-family="inherit">更多需求进入价格</text>
    <text x="70" y="250" font-size="10" fill="var(--muted)" font-family="inherit">同样的 500 户新增需求，因供给弹性不同，价格涨幅相差 15 个百分点。</text>
    <text x="70" y="274" font-size="10" fill="var(--muted)" font-family="inherit">单位：户、百分比；教学假设，不是实际城市数据。</text>
  </svg>
  <figcaption>图 2：住房供给弹性算例。10,000 户城市新增 5%（500 户）需求；供给弹性 0.5 时价格上升 10%，弹性 0.2 时价格上升 25%，新增住房都为 5%。单位为户、百分比，数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-spatial-compare-title fig-spatial-compare-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-spatial-compare-title">高供给弹性与低供给弹性的价格响应对比</title>
    <desc id="fig-spatial-compare-desc">同样新增 5% 住房需求，高弹性城市价格上升 10%，低弹性城市价格上升 25%；高弹性更容易扩容，低弹性更容易把增长转成租金。教学对比图。</desc>
    <rect x="14" y="38" width="204" height="160" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="62" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">高供给弹性</text>
    <text x="28" y="84" font-size="9.6" fill="var(--muted)" font-family="inherit">土地与建设约束较松</text>
    <line x1="34" y1="168" x2="188" y2="168" stroke="var(--border)" stroke-width="1"></line>
    <rect x="48" y="124" width="34" height="44" fill="var(--accent)" opacity="0.7"></rect>
    <rect x="112" y="108" width="34" height="60" fill="var(--accent)" opacity="0.45"></rect>
    <text x="65" y="116" font-size="9" text-anchor="middle" fill="var(--text)" font-family="inherit">需求</text>
    <text x="129" y="100" font-size="9" text-anchor="middle" fill="var(--text)" font-family="inherit">供给</text>
    <text x="28" y="190" font-size="10" fill="var(--muted)" font-family="inherit">价格 +10%；新增供给 5%</text>
    <rect x="242" y="38" width="204" height="160" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="62" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">低供给弹性</text>
    <text x="256" y="84" font-size="9.6" fill="var(--muted)" font-family="inherit">土地与建设约束较紧</text>
    <line x1="262" y1="168" x2="416" y2="168" stroke="var(--border)" stroke-width="1"></line>
    <rect x="276" y="112" width="34" height="56" fill="var(--accent)" opacity="0.7"></rect>
    <rect x="340" y="90" width="34" height="78" fill="var(--accent)" opacity="0.45"></rect>
    <text x="293" y="104" font-size="9" text-anchor="middle" fill="var(--text)" font-family="inherit">需求</text>
    <text x="357" y="82" font-size="9" text-anchor="middle" fill="var(--text)" font-family="inherit">供给</text>
    <text x="256" y="190" font-size="10" fill="var(--muted)" font-family="inherit">价格 +25%；新增供给仍 5%</text>
    <rect x="14" y="238" width="432" height="58" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="262" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">同样的需求冲击，价格与空间扩张的分工不同</text>
    <text x="28" y="282" font-size="10" fill="var(--muted)" font-family="inherit">低弹性不是“市场失败”的自动证据；它还可能是基础设施、生态或社区约束的选择。</text>
  </svg>
  <figcaption>图 3：高供给弹性与低供给弹性的价格响应对比。同样新增 5% 需求，高弹性城市价格上升 10%，低弹性城市上升 25%；高弹性更容易扩容，低弹性更容易把增长转成租金。教学对比图，数字为假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-spatial-boundary-title fig-spatial-boundary-desc" viewBox="0 0 460 340" width="100%">
    <title id="fig-spatial-boundary-title">城市空间模型的六个适用边界</title>
    <desc id="fig-spatial-boundary-desc">检查就业是否单中心、土地产权是否可执行、通勤成本是否完整、住房供给是否受管制、交通投资是否诱发新增出行、分配后果是否被忽略；任一项改变，地租与供给结论都会变。教学边界清单。</desc>
    <rect x="14" y="34" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="58" font-size="10.3" fill="var(--text)" font-family="inherit">1. 就业是否真在单中心？多中心与远程办公改变通勤方向</text>
    <rect x="14" y="80" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="104" font-size="10.3" fill="var(--text)" font-family="inherit">2. 土地产权可执行吗？配给规则会替代价格信号</text>
    <rect x="14" y="126" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="150" font-size="10.3" fill="var(--text)" font-family="inherit">3. 通勤成本算全了吗？时间、换乘、可靠性与拥挤都要计入</text>
    <rect x="14" y="172" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="196" font-size="10.3" fill="var(--text)" font-family="inherit">4. 住房供给受什么约束？土地、容积率、建设周期与社区反对</text>
    <rect x="14" y="218" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="242" font-size="10.3" fill="var(--text)" font-family="inherit">5. 交通投资会诱发新增出行吗？短期减堵不等于长期减堵</text>
    <rect x="14" y="264" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="288" font-size="10.3" fill="var(--text)" font-family="inherit">6. 分配后果被看见了吗？低收入家庭可能承担更长通勤</text>
    <text x="28" y="326" font-size="10" fill="var(--muted)" font-family="inherit">六项都改变结论；平均地租和平均通勤时间不是完整的福利判断。</text>
  </svg>
  <figcaption>图 4：城市空间模型的六个适用边界。就业结构、土地产权、通勤成本口径、住房供给约束、交通诱发需求和分配后果会改变结论；教学边界清单，不是规划建议书。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-044-urbangrowth-5-zh-t wbf-eco-044-urbangrowth-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-044-urbangrowth-5-zh-t">城镇人口年增长率：五国（1990—2024）</title>
<desc id="wbf-eco-044-urbangrowth-5-zh-d">世界银行城镇人口年增长率年度序列；1990—2024 年五国完整年度观测，共 35 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,180.8 53.2,104.4 64.4,133.0 75.5,135.1 86.7,137.6 97.9,138.7 109.1,56.7 120.2,64.4 131.4,70.9 142.6,79.5 153.8,69.4 164.9,107.9 176.1,98.0 187.3,102.3 198.5,120.6 209.6,123.2 220.8,118.5 232.0,110.4 243.2,140.1 254.4,127.5 265.5,155.9 276.7,62.3 287.9,134.0 299.1,129.9 310.2,139.1 321.4,126.4 332.6,132.0 343.8,138.0 354.9,149.6 366.1,156.1 377.3,177.7 388.5,165.7 399.6,199.2 410.8,209.6 422.0,208.0"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,137.7 53.2,138.1 64.4,139.4 75.5,140.9 86.7,142.8 97.9,143.7 109.1,143.9 120.2,144.3 131.4,144.4 142.6,144.4 153.8,143.8 164.9,142.6 176.1,142.8 187.3,143.4 198.5,143.0 209.6,143.9 220.8,144.7 232.0,145.4 243.2,146.5 254.4,145.6 265.5,144.8 276.7,147.6 287.9,154.1 299.1,155.1 310.2,157.4 321.4,159.6 332.6,160.0 343.8,161.1 354.9,163.2 366.1,165.1 377.3,167.3 388.5,171.8 399.6,173.0 410.8,170.7 422.0,170.8"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,180.7 53.2,172.8 64.4,168.7 75.5,168.6 86.7,170.0 97.9,170.5 109.1,171.4 120.2,171.2 131.4,173.7 142.6,176.4 153.8,179.9 164.9,184.3 176.1,186.0 187.3,188.1 198.5,186.7 209.6,187.5 220.8,187.2 232.0,188.7 243.2,190.1 254.4,193.5 265.5,196.0 276.7,198.2 287.9,198.3 299.1,199.8 310.2,199.2 321.4,199.7 332.6,200.7 343.8,204.1 354.9,207.9 366.1,210.9 377.3,213.3 388.5,215.3 399.6,203.4 410.8,195.8 422.0,191.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,147.3 53.2,149.4 64.4,151.9 75.5,155.1 86.7,157.5 97.9,157.8 109.1,157.1 120.2,154.1 131.4,151.2 142.6,153.4 153.8,161.2 164.9,168.6 176.1,172.1 187.3,175.1 198.5,177.7 209.6,179.5 220.8,181.2 232.0,182.9 243.2,184.6 254.4,186.4 265.5,187.7 276.7,188.3 287.9,188.5 299.1,188.7 310.2,189.0 321.4,189.6 332.6,190.6 343.8,191.8 354.9,193.2 366.1,194.3 377.3,196.5 388.5,201.0 399.6,203.2 410.8,200.6 422.0,199.9"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,82.7 53.2,86.0 64.4,87.6 75.5,87.6 86.7,88.4 97.9,89.1 109.1,90.4 120.2,91.3 131.4,91.7 142.6,91.7 153.8,91.3 164.9,90.8 176.1,90.8 187.3,91.1 198.5,91.4 209.6,92.2 220.8,93.8 232.0,97.0 243.2,97.2 254.4,97.9 265.5,98.4 276.7,99.0 287.9,100.5 299.1,102.8 310.2,105.5 321.4,109.1 332.6,111.5 343.8,113.2 354.9,117.1 366.1,120.9 377.3,123.3 388.5,124.8 399.6,125.4 410.8,125.8 422.0,126.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">6.3 %/年</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-0.3 %/年</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">印度</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">美国</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">巴西</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">尼日利亚</text>
</svg>
  <figcaption>图 5：城镇人口年增长率：五国（1990—2024）。单位：%/年；样本：1990—2024 年5国完整年度序列，共 35 个年度观测（中国、印度、美国、巴西、尼日利亚）；数据来源：World Bank Open Data（SP.URB.GROW），见来源[13]；可复算数据表：docs/data-verification/wb-eco-044-urbangrowth.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-044-urban-population-6-zh-t wbf-eco-044-urban-population-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-044-urban-population-6-zh-t">城市人口：五国（1960—2025）</title>
<desc id="wbf-eco-044-urban-population-6-zh-d">世界银行城市人口年度序列，按亿人换算；1960—2025 年五国完整年度数据，共 66 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,201.5 47.8,202.3 53.7,204.4 59.5,204.5 65.4,202.2 71.2,202.0 77.1,201.5 82.9,201.1 88.8,200.6 94.6,200.1 100.5,199.6 106.3,199.0 112.2,198.6 118.0,197.9 123.8,197.4 129.7,196.6 135.5,196.0 141.4,195.4 147.2,194.3 153.1,192.1 158.9,190.9 164.8,189.1 170.6,187.8 176.5,185.3 182.3,182.2 188.2,180.3 194.0,178.0 199.8,175.7 205.7,173.9 211.5,172.3 217.4,171.5 223.2,169.3 229.1,167.5 234.9,165.7 240.8,163.9 246.6,162.1 252.5,158.2 258.3,154.4 264.2,150.4 270.0,146.6 275.8,142.2 281.7,138.7 287.5,134.9 293.4,130.9 299.2,127.5 305.1,124.0 310.9,120.2 316.8,116.0 322.6,112.8 328.5,109.0 334.3,106.3 340.2,99.3 346.0,95.4 351.8,91.1 357.7,87.1 363.5,82.4 369.4,77.8 375.2,73.3 381.1,69.4 386.9,65.8 392.8,63.3 398.6,60.1 404.5,58.9 410.3,58.3 416.2,57.5 422.0,56.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,202.4 47.8,201.9 53.7,201.4 59.5,200.9 65.4,200.4 71.2,199.9 77.1,199.5 82.9,199.1 88.8,198.7 94.6,198.4 100.5,198.0 106.3,197.7 112.2,197.4 118.0,197.1 123.8,196.8 129.7,196.5 135.5,196.3 141.4,196.0 147.2,195.6 153.1,195.3 158.9,195.0 164.8,194.7 170.6,194.3 176.5,194.0 182.3,193.7 188.2,193.3 194.0,193.0 199.8,192.6 205.7,192.2 211.5,191.8 217.4,191.3 223.2,190.7 229.1,190.1 234.9,189.4 240.8,188.8 246.6,188.1 252.5,187.5 258.3,186.8 264.2,186.2 270.0,185.5 275.8,185.0 281.7,184.4 287.5,183.9 293.4,183.5 299.2,183.0 305.1,182.5 310.9,181.9 316.8,181.5 322.6,181.0 328.5,180.6 334.3,180.2 340.2,179.8 346.0,179.5 351.8,179.1 357.7,178.8 363.5,178.4 369.4,178.1 375.2,177.8 381.1,177.6 386.9,177.5 392.8,177.4 398.6,177.3 404.5,177.0 410.3,176.6 416.2,176.1 422.0,175.8"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,214.6 47.8,214.3 53.7,214.1 59.5,213.8 65.4,213.5 71.2,213.3 77.1,213.0 82.9,212.7 88.8,212.4 94.6,212.1 100.5,211.8 106.3,211.4 112.2,211.0 118.0,210.6 123.8,210.3 129.7,210.0 135.5,209.8 141.4,209.6 147.2,209.5 153.1,209.3 158.9,209.2 164.8,209.1 170.6,208.9 176.5,208.8 182.3,208.7 188.2,208.5 194.0,208.4 199.8,208.3 205.7,208.2 211.5,208.1 217.4,208.0 223.2,207.9 229.1,207.8 234.9,207.7 240.8,207.7 246.6,207.6 252.5,207.5 258.3,207.5 264.2,207.4 270.0,207.3 275.8,207.3 281.7,207.1 287.5,206.7 293.4,206.3 299.2,205.8 305.1,205.4 310.9,205.1 316.8,204.9 322.6,204.6 328.5,204.4 334.3,204.3 340.2,204.3 346.0,204.3 351.8,204.3 357.7,204.3 363.5,204.3 369.4,204.3 375.2,204.3 381.1,204.3 386.9,204.3 392.8,204.3 398.6,204.4 404.5,204.5 410.3,204.6 416.2,204.6 422.0,204.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,215.3 47.8,215.2 53.7,215.0 59.5,214.8 65.4,214.7 71.2,214.5 77.1,214.4 82.9,214.3 88.8,214.2 94.6,214.1 100.5,214.0 106.3,214.0 112.2,213.9 118.0,213.9 123.8,213.9 129.7,213.9 135.5,214.0 141.4,214.0 147.2,214.0 153.1,214.0 158.9,214.0 164.8,213.9 170.6,214.0 176.5,214.0 182.3,214.0 188.2,214.0 194.0,214.0 199.8,214.0 205.7,214.0 211.5,213.9 217.4,213.8 223.2,213.7 229.1,213.6 234.9,213.5 240.8,213.5 246.6,213.5 252.5,213.4 258.3,213.4 264.2,213.4 270.0,213.4 275.8,213.4 281.7,213.4 287.5,213.3 293.4,213.3 299.2,213.3 305.1,213.3 310.9,213.3 316.8,213.3 322.6,213.4 328.5,213.4 334.3,213.4 340.2,213.6 346.0,213.6 351.8,213.5 357.7,213.5 363.5,213.4 369.4,213.2 375.2,213.2 381.1,213.1 386.9,213.1 392.8,213.0 398.6,213.0 404.5,213.0 410.3,212.9 416.2,212.9 422.0,212.9"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,211.1 47.8,210.7 53.7,210.3 59.5,209.8 65.4,209.3 71.2,208.8 77.1,208.3 82.9,207.7 88.8,207.1 94.6,206.5 100.5,205.8 106.3,205.1 112.2,204.4 118.0,203.5 123.8,202.6 129.7,201.6 135.5,200.5 141.4,199.4 147.2,198.3 153.1,197.2 158.9,196.1 164.8,195.0 170.6,194.0 176.5,193.0 182.3,191.9 188.2,190.9 194.0,189.8 199.8,188.7 205.7,187.6 211.5,186.5 217.4,185.3 223.2,184.1 229.1,182.9 234.9,181.7 240.8,180.4 246.6,179.2 252.5,177.9 258.3,176.6 264.2,175.2 270.0,173.9 275.8,172.4 281.7,170.9 287.5,169.4 293.4,167.8 299.2,166.2 305.1,164.6 310.9,162.9 316.8,161.2 322.6,159.5 328.5,157.7 334.3,155.8 340.2,154.0 346.0,152.3 351.8,150.6 357.7,148.9 363.5,147.2 369.4,145.5 375.2,143.8 381.1,142.1 386.9,140.4 392.8,138.8 398.6,137.3 404.5,135.8 410.3,134.2 416.2,132.5 422.0,130.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">10 亿人</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-0.2 亿人</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 6：城市人口：五国（1960—2025）。单位：亿人；样本：1960—2025 年5国完整年度序列，共 66 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（SP.URB.TOTL），见来源[14]；可复算数据表：docs/data-verification/wb-eco-044-urban-population.csv。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-044-largest-city-share-7-zh-t wbf-eco-044-largest-city-share-7-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-044-largest-city-share-7-zh-t">最大城市占城市人口比重：五国（1960—2025）</title>
<desc id="wbf-eco-044-largest-city-share-7-zh-d">世界银行最大城市人口占城市人口比重年度序列，1960—2025 年五国完整年度数据，共 66 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,203.2 47.8,202.8 53.7,200.5 59.5,200.9 65.4,204.2 71.2,204.3 77.1,205.0 82.9,205.7 88.8,206.5 94.6,207.3 100.5,208.0 106.3,208.7 112.2,209.3 118.0,210.1 123.8,210.7 129.7,211.5 135.5,212.1 141.4,212.6 147.2,213.1 153.1,213.7 158.9,213.7 164.8,214.0 170.6,214.0 176.5,214.4 182.3,215.0 188.2,215.0 194.0,215.2 199.8,215.3 205.7,215.3 211.5,215.2 217.4,214.8 223.2,214.7 229.1,214.4 234.9,214.1 240.8,213.8 246.6,213.5 252.5,213.6 258.3,213.7 264.2,213.7 270.0,213.7 275.8,213.8 281.7,213.8 287.5,213.9 293.4,214.0 299.2,214.1 305.1,214.1 310.9,214.1 316.8,214.2 322.6,214.1 328.5,214.0 334.3,213.9 340.2,214.3 346.0,214.3 351.8,214.3 357.7,214.4 363.5,214.4 369.4,214.5 375.2,214.5 381.1,214.4 386.9,214.4 392.8,214.2 398.6,214.1 404.5,213.8 410.3,213.5 416.2,213.2 422.0,212.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,173.3 47.8,173.8 53.7,174.3 59.5,174.7 65.4,175.0 71.2,175.3 77.1,175.4 82.9,175.5 88.8,175.5 94.6,175.4 100.5,175.6 106.3,176.5 112.2,177.3 118.0,178.0 123.8,178.7 129.7,179.4 135.5,180.0 141.4,180.7 147.2,181.5 153.1,182.2 158.9,182.8 164.8,183.1 170.6,183.5 176.5,183.8 182.3,184.2 188.2,184.5 194.0,184.9 199.8,185.3 205.7,185.7 211.5,186.1 217.4,186.5 223.2,186.8 229.1,187.1 234.9,187.5 240.8,187.8 246.6,188.1 252.5,188.4 258.3,188.7 264.2,188.9 270.0,189.1 275.8,189.4 281.7,189.8 287.5,190.1 293.4,190.5 299.2,190.8 305.1,191.1 310.9,191.5 316.8,191.8 322.6,192.1 328.5,192.3 334.3,192.5 340.2,192.7 346.0,192.9 351.8,193.0 357.7,193.2 363.5,193.3 369.4,193.5 375.2,193.6 381.1,193.6 386.9,193.8 392.8,193.9 398.6,193.9 404.5,194.0 410.3,194.2 416.2,194.4 422.0,194.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,88.0 47.8,85.9 53.7,83.8 59.5,81.6 65.4,79.2 71.2,76.9 77.1,75.5 82.9,74.8 88.8,74.1 94.6,73.4 100.5,72.6 106.3,73.7 112.2,73.8 118.0,73.9 123.8,73.4 129.7,72.2 135.5,71.5 141.4,71.0 147.2,70.4 153.1,69.8 158.9,69.0 164.8,68.4 170.6,67.8 176.5,67.2 182.3,66.6 188.2,65.9 194.0,64.8 199.8,63.5 205.7,62.1 211.5,60.7 217.4,59.1 223.2,58.7 229.1,58.6 234.9,58.4 240.8,58.2 246.6,57.9 252.5,57.6 258.3,57.4 264.2,57.2 270.0,56.9 275.8,56.7 281.7,57.2 287.5,59.4 293.4,62.5 299.2,65.3 305.1,67.3 310.9,68.5 316.8,69.6 322.6,70.4 328.5,70.8 334.3,70.6 340.2,70.3 346.0,70.0 351.8,69.7 357.7,69.3 363.5,69.0 369.4,68.8 375.2,68.6 381.1,68.2 386.9,68.3 392.8,68.1 398.6,67.7 404.5,67.5 410.3,67.2 416.2,67.0 422.0,66.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,199.7 47.8,200.2 53.7,200.7 59.5,201.2 65.4,201.6 71.2,202.1 77.1,202.5 82.9,202.8 88.8,203.1 94.6,203.4 100.5,203.5 106.3,203.7 112.2,204.0 118.0,204.2 123.8,204.3 129.7,204.4 135.5,204.4 141.4,204.5 147.2,204.6 153.1,204.7 158.9,204.9 164.8,204.9 170.6,204.9 176.5,204.9 182.3,204.8 188.2,204.7 194.0,204.4 199.8,203.0 205.7,203.3 211.5,202.5 217.4,202.4 223.2,202.4 229.1,202.5 234.9,202.6 240.8,202.6 246.6,202.7 252.5,202.9 258.3,203.1 264.2,203.3 270.0,203.5 275.8,203.6 281.7,203.6 287.5,203.6 293.4,203.7 299.2,203.7 305.1,203.6 310.9,203.5 316.8,203.4 322.6,203.3 328.5,203.1 334.3,203.0 340.2,202.4 346.0,202.4 351.8,202.4 357.7,202.5 363.5,202.6 369.4,202.8 375.2,202.9 381.1,202.9 386.9,203.0 392.8,203.0 398.6,203.0 404.5,203.0 410.3,203.1 416.2,203.2 422.0,203.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,191.5 47.8,191.7 53.7,192.0 59.5,192.4 65.4,192.8 71.2,193.2 77.1,193.6 82.9,194.0 88.8,194.4 94.6,194.8 100.5,195.2 106.3,195.7 112.2,196.2 118.0,196.8 123.8,197.5 129.7,198.2 135.5,198.9 141.4,199.5 147.2,200.1 153.1,200.7 158.9,200.8 164.8,200.9 170.6,201.0 176.5,201.1 182.3,201.2 188.2,201.2 194.0,201.3 199.8,201.3 205.7,201.3 211.5,201.3 217.4,201.4 223.2,201.4 229.1,201.5 234.9,201.5 240.8,201.6 246.6,201.6 252.5,201.6 258.3,201.6 264.2,201.6 270.0,201.7 275.8,201.7 281.7,201.9 287.5,201.9 293.4,201.7 299.2,201.6 305.1,201.5 310.9,201.3 316.8,201.2 322.6,201.0 328.5,200.8 334.3,200.7 340.2,200.5 346.0,200.2 351.8,200.0 357.7,199.7 363.5,199.4 369.4,199.0 375.2,198.7 381.1,198.3 386.9,198.0 392.8,197.7 398.6,197.3 404.5,196.9 410.3,196.6 416.2,196.4 422.0,196.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">37.1 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">0.3 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1960</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 7：最大城市占城市人口比重：五国（1960—2025）。单位：%；样本：1960—2025 年5国完整年度序列，共 66 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（EN.URB.LCTY.UR.ZS），见来源[15]；可复算数据表：docs/data-verification/wb-eco-044-largest-city-share.csv。</figcaption>
</figure>

## 常见误解

**“地租高只是因为投机。”** 地租首先反映可达性和稀缺性：靠近就业中心、学校、交通和公共服务的土地，家庭愿意付更高价格。投机可以放大波动，但不能解释地租梯度的基本形状[1]。

**“住房供给弹性越大越好。”** 高弹性可以压低房价涨幅，但也可能把城市推向低密度扩张，增加基础设施、通勤和生态成本[2]。供给弹性是条件，不是单一目标。

**“拥堵收费只是政府多收一笔钱。”** 拥堵的外部成本来自每辆车给别人增加的时间损失；收费是把这部分成本放回出行决策。收入怎么用、是否配套公共交通，决定了公平后果（本文判断）。

### 决策单：地租梯度与城市半径、通勤成本与拥堵外部性、住房供给弹性与空间扩张 怎么放进同一张表

这张单子不为《城市土地与通勤：空间均衡的价格账》复述定义，而是把“地租梯度与城市半径”“通勤成本与拥堵外部性”“住房供给弹性与空间扩张”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，地租梯度与城市半径的哪一种变化会让住房供给弹性与空间扩张改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住地租梯度与城市半径的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和通勤成本与拥堵外部性的边界在哪里？““地租高只是因为投机。””这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写通勤成本与拥堵外部性与住房供给弹性与空间扩张的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-044｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-044｜最后写反证。若地租梯度与城市半径上升而住房供给弹性与空间扩张没有按预期变化，可能是通勤成本与拥堵外部性被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-044｜再把制度放回来。地租梯度与城市半径不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-044｜如果只能保留一行，就保留住房供给弹性与空间扩张的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-044｜这张单子不是一次性作业。每读到一个新数字，就回到“地租梯度与城市半径”或“住房供给弹性与空间扩张”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-044｜存档时把《城市土地与通勤：空间均衡的价格账》的“地租梯度与城市半径”与“住房供给弹性与空间扩张”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-044｜来源怎么用：完整出处见文末来源。这条来自World Bank，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 关联

- 与 **ECO-028 城市区域与空间** 的关系：母文给出集聚、住房、交通和区域结构的总体框架；本文把地租梯度、通勤成本和供给弹性写成可计算的价格账。
- 与 **ECO-029 环境能源与农业** 的关系：土地扩张和通勤会带来环境外部成本，空间政策不能只看房价。
- 与 **ECO-038 外部性、庇古税与总量控制** 的关系：拥堵收费是外部性定价的一个城市案例，但道路容量和替代方式决定工具效果。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 概念辨别：空间均衡中的“净区位成本”包含哪三部分？为什么中心地租高、外围地租低，但家庭未必都住中心？
2. 计算：中心地租 5,000 元/平方米、边缘 600 元/平方米、梯度 400 元/公里，城市半径是多少？若梯度降到 300 元/公里，半径变成多少？
3. 适用条件：一座城市新增 5% 住房需求，但土地供应受严格管制、建设周期很长。价格、通勤距离和低密度扩张分别可能怎样变化？说明两项需要一起评估的条件。
4. 用 100 字说明“城市土地与通勤：空间均衡的价格账”里的核心指标，必须写出分母和单位。
5. 把“地租梯度与城市半径”与“通勤成本与拥堵外部性”各写成一个可观察变量，并指出二者的时间差。
6. 给“住房供给弹性与空间扩张”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《城市土地与通勤：空间均衡的价格账》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《城市土地与通勤：空间均衡的价格账》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《城市土地与通勤：空间均衡的价格账》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **概念迁移。** 把《城市土地与通勤：空间均衡的价格账》中“地租梯度与城市半径”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
11. **回源核对。** 回到来源[1]《World Development Report 2009: Reshaping Economic Geography》，找出正文关于“地租梯度与城市半径”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《城市土地与通勤：空间均衡的价格账》中哪一个结论需要重写。
12. **来源复核（高阶）。** 在《城市土地与通勤：空间均衡的价格账》中，核心来源[1]《World Development Report 2009: Reshaping Economic Geography》（World Bank）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 ECO-028 城市区域与空间 的关系：母文给出集聚、住房、交通和区域结构的总体框架；本文把地租梯度、通勤成本和供给弹性写成可计算的价格账。请结合《城市土地与通勤：空间均衡的价格账》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 World Bank 的《World Development Report 2009: Reshaping Economic Geography》（https://documents.worldbank.org/en/publication/documents-reports/documentdetail/730971468139804495，访问日期 2026-11-23），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 ECO-028 城市区域与空间 的关系：母文给出集聚、住房、交通和区域结构的总体框架；本文把地租梯度、通勤成本和供给弹性写成可计算的价格账。结合本文的核心内容：城市空间均衡（spatial equilibrium）指在一个城市内部，家庭与企业通过选择区位、住房面积和通勤方式，使不同地点的净效用大致相等：靠近就业中心的地方地租更高，远离中心的地方通勤成本更高，二者相互抵消。 作答时还应写出边界或反例：单中心模型假定大多数就业集中在中心；多中心、郊区就业和远程办公会改变通勤方向与地租梯度（本文判断）。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-044-01"></div>

<div data-photo="PH-ECO-044-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] World Bank | 用于核对经济地理是生产、人口与生活水平在空间上的集中与分散过程，以及可达性、城市扩张和土地制度对空间结果的影响；正文不把某个城市的地租或通勤数字写成统计。 |
| [2] OECD Publishing | 用于核对城市扩张涉及密度、土地消费、交通与环境成本，且政策评估需要同时看住房、通勤和基础设施；正文不引用具体城市统计。 |
| [3] Our World in Data | 用于核对城市化是城市人口占比上升的过程、各国城乡定义不同、比较城市人口占比需先核对口径；正文不把全球城市化率写成某一年的实测值。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Commercial service imports (current US$)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“110400:HOUSING, WATER, ELECTRICITY, GAS, AND OTHER FUELS”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“9060000:ACTUAL HOUSING, WATER, ELECTRICITY, GAS AND OTHER FUELS”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“9260000:INDIVIDUAL CONSUMPTION EXPENDITURE BY HOUSEHOLDS WITHOUT HOUSING”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Persons aged 15 to 29 years with adequate housing (% of persons aged 15 to 29 years with disability i.e. at least a lot of functional difficulty)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Persons aged 15 to 29 years with adequate housing (% of persons aged 15 to 29 years with any degree of functional difficulty)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] 世界银行 | 用于展示五国城镇化速度的长期差异；城镇人口增长不等同于建成区扩张或住房需求，需结合定义与迁移数据解读。 |
| [14] 世界银行 | 用于展示五国城市人口规模；城市人口是人口统计口径，不直接等同于城市土地价格或通勤成本。 |
| [15] 世界银行 | 用于展示五国最大城市占城市人口比重；反映城市体系的集中度，不等于土地分区或通勤成本的因果估计。 |

## 来源

1. World Bank, *World Development Report 2009: Reshaping Economic Geography*. https://documents.worldbank.org/en/publication/documents-reports/documentdetail/730971468139804495
2. OECD, *Rethinking Urban Sprawl: Moving Towards Sustainable Cities*. https://doi.org/10.1787/9789264189881-en
3. Our World in Data, *Urbanization*. https://ourworldindata.org/urbanization
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Commercial service imports (current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/TM.VAL.SERV.CD.WT>（访问日期：2026-12-19）
8. World Bank. *110400:HOUSING, WATER, ELECTRICITY, GAS, AND OTHER FUELS — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110400>（访问日期：2026-12-19）
9. World Bank. *9060000:ACTUAL HOUSING, WATER, ELECTRICITY, GAS AND OTHER FUELS — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9060000>（访问日期：2026-12-19）
10. World Bank. *9260000:INDIVIDUAL CONSUMPTION EXPENDITURE BY HOUSEHOLDS WITHOUT HOUSING — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9260000>（访问日期：2026-12-19）
11. World Bank. *Persons aged 15 to 29 years with adequate housing (% of persons aged 15 to 29 years with disability i.e. at least a lot of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_al_alot_dfcl_1529>（访问日期：2026-12-19）
12. World Bank. *Persons aged 15 to 29 years with adequate housing (% of persons aged 15 to 29 years with any degree of functional difficulty) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/ad_hsng_any_dfcl_1529>（访问日期：2026-12-19）
13. World Bank. *World Bank Open Data indicator SP.URB.GROW: Urban population growth (annual %)*. World Bank. <https://data.worldbank.org/indicator/SP.URB.GROW>（访问日期：2026-12-21）
14. World Bank. *World Bank Open Data indicator SP.URB.TOTL: Urban population*. World Bank. <https://data.worldbank.org/indicator/SP.URB.TOTL>（访问日期：2026-12-21）
15. World Bank. *World Bank Open Data indicator EN.URB.LCTY.UR.ZS: Population in the largest city (% of urban population)*. World Bank. <https://data.worldbank.org/indicator/EN.URB.LCTY.UR.ZS>（访问日期：2026-12-21）
