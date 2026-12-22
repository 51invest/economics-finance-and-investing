---
lang: zh-CN
title: "矩阵、微积分与数值稳定"
slug: matrices-calculus-and-numerical-stability
summary: "矩阵运算和微积分是量化分析的骨架，但条件数、尺度和浮点误差会让同一个公式给出不同答案。"
---

## 定义

**矩阵**把线性变换写成行列结构；方阵可逆当且仅当行列式不为零，**条件数**衡量输入的小误差会被放大多少。**特征值**描述矩阵在特定方向上的伸缩。**导数**是局部变化率，**梯度**是多元函数增长最快的方向；**泰勒展开**用一阶、二阶项近似函数。数值稳定指算法在浮点误差下仍给出可信结果。

## 直觉

矩阵像一张把多个变量同时摆上桌的表格，解线性方程组就是找一组数让所有方程同时成立。微积分则像放大镜：在很小的范围内，把弯曲的函数看成一条直线，用斜率近似变化。数值稳定是“放大镜不能把噪声放大”：如果矩阵接近奇异，输入的一点点误差会被放大成很大的解误差；如果差分步长太小，浮点舍入又会吃掉有效数字。金融模型里的回归、协方差、组合优化和期权定价，最后都会落到这两件事上。

## 机制

解线性方程组时，直接求逆在条件数很大时会把舍入误差放大；LU、QR 或带正则化的最小二乘更稳。回归中的共线性使设计矩阵接近奇异，系数估计方差变大，符号也可能反转。优化中，尺度差异会让梯度下降在某一方向震荡；标准化、预条件和对数变换能改善条件数。泰勒近似只在局部有效，步长太大时二阶项不可忽略。浮点数有有效位数，连续相减会损失精度，应避免用大数减小数[2][3]。

## 例子与计算

假设矩阵 A = [[1, 1], [1, 1.0001]]，行列式约 0.0001，条件数约 4 万。若 b 的第二项有 0.0001 的误差，解可能变化约 1 个单位；看起来精确的输入会给出完全不同的系数。再假设函数 f(x)=x² 在 x=10 处用一阶泰勒近似，f(10.1)≈100+20×0.1=102，真实值 102.01，误差 0.01；步长增到 1，近似 120，真实 121，误差 1。标准化前后梯度尺度差 1,000 倍时，学习率对其中一个变量过大、对另一个过小。以上为教学示例。

## 第二个算例：近奇异矩阵与差分步长

考虑方程组 x + y = 2，x + 1.01y = 2.01，解为 x = 1、y = 1。若第二个右端只增加 0.001，变成 2.011，方程变为 x + 1.01y = 2.011，解得 y = 1.1、x = 0.9；右端 0.05% 的变化导致解 10% 的变化。矩阵 [[1,1],[1,1.01]] 的条件数约为 400，误差会被放大数百倍。另一个例子：用前向差分估计 f(x) = x² 在 x = 3 的导数，步长 0.01 时 (3.01² − 9)/0.01 = 6.01；步长 1e-8 时，浮点舍入可能让结果偏离 6。步长不是越小越好，需要在截断误差和舍入误差之间取平衡。以上为教学算例。

## 边界与误区

第一，可逆不等于良态：行列式很小或条件数很大时，求逆结果不可信。第二，相关系数高不等于必须删除变量，要看经济含义和预测目标。第三，梯度为零只是局部驻点，不保证全局最优；非凸问题还要多起点和约束检查。第四，泰勒近似不是全局公式，远离展开点会失真。第五，提高浮点精度能减少舍入误差，但不能修复病态问题本身。

## 失败模式

第一种失败是用正规方程解最小二乘：AᵀA 会把条件数平方，原本 400 的条件数变成 160,000，数值误差急剧放大；应使用 QR 或 SVD。第二种失败是变量量纲差异太大：一个变量以元计、另一个以百万计，矩阵列尺度相差六个数量级，求解器会把小变量当成噪声；应先标准化或缩放。第三种失败是把差分步长设得过小，浮点舍入淹没导数；应使用中心差分、解析导数或自动微分。第四种失败是把线性近似外推到远离展开点的区域，曲率大时误差不可控。第五种失败是忽略浮点精度和并行求和顺序，协方差矩阵可能失去正定性。

## 三问自检

第一，矩阵的条件数是多少，是否接近奇异，是否需要 QR/SVD 或正则化？第二，变量是否在同一量纲，是否需要标准化，求和的数值范围是否可控？第三，近似的步长和展开点是否合理，误差是否有解析或数值上界？三问之外，还要把“模型可解”与“结果可信”分开：解出来不等于解对了。

## 相邻概念与反例

数值稳定容易和模型正确、算法收敛混淆。模型正确指方程设定符合经济或统计关系；算法收敛指迭代在有限步内停下来；数值稳定指输入的小误差不会被放大成不可信的解。三者不是一回事：一个正确的模型可能因为矩阵近奇异而数值不稳定，一个收敛的算法可能收敛到错误的解。反例是“残差小就是解对”：近奇异方程组的残差可以很小，但解对输入误差极其敏感；此时应看条件数、奇异值和交叉验证，而不是只看残差。另一个反例是“步长越小越精确”：有限差分步长过小会被浮点舍入淹没，误差反而上升。比较数值方法，应同时看误差上界、条件数、计算成本和可复现性。

## 适用边界

本文的数值稳定框架适用于矩阵可显式构造、条件数可估计、且误差来源可分离的线性代数和优化问题。若矩阵来自黑箱模拟、维度极高无法求奇异值，或误差主要来自数据而非算法，条件数分析只能提供部分信息。它不适用于把收敛速度当作正确性，也不适用于忽略单位缩放和稀疏结构的通用求解器。使用时先缩放、再看条件数和残差，并用高精度或解析解做小规模校验；小残差不是解正确的证明。

最后，若模型含不等式约束或非凸目标，条件数只能解释局部误差；应同时检查活跃约束、步长和初始值，并用多起点复算，避免把局部收敛当成全局最优。

若矩阵含缺失值，先检查插补是否改变条件数；不同插补方案的解应并列报告，并做敏感性分析。

并保留可复算的中间记录与脚本。

## 关联

- RES-025 数学基础：本文的相邻主文，先读它再读本补篇。
- RES-006 指数化对数与增长率：本文的相邻主文，先读它再读本补篇。
- RES-009 概率分布与期望方差：本文的相邻主文，先读它再读本补篇。
- RES-013 线性回归入门：本文的相邻主文，先读它再读本补篇。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料说明

本文用 NIST Physical Measurement Laboratory、OpenStax, Rice University、Cambridge University Press, 2020 核对定义、制度或统计口径；具体条款、数字与日期以来源原文为准[1][2][3]。

## 研究问题

矩阵、微积分和数值方法要回答的是“这个计算在什么条件下可信”。同一个公式，在条件数很差、步长不合适或浮点精度不足时，会给出看起来精确但完全错误的答案。

## 输入

输入包括矩阵、向量、函数、参数、步长、迭代上限和精度要求；还要记录单位、量纲、数据范围和缺失值处理。

## 假设

假设矩阵可逆或满秩、函数连续可微、步长足够小、浮点误差可控。若条件数接近机器精度倒数，求逆和差分会被舍入误差放大。

## 步骤

先做量纲和尺度检查，再看条件数或谱半径，选择直接法或迭代法；对差分要同时试多个步长，观察结果是否稳定，而不是只取一个看起来最好的。

## 结果解读

同时报告数值、残差、条件数和误差量级。结果接近零不代表没有误差；若残差很大或对步长敏感，结论只能当近似。

## 失败条件

奇异或近奇异矩阵、病态问题、步长过大或过小、迭代不收敛、浮点溢出和下溢、单位不一致，都会让计算失效。

## 复现与验证

保留矩阵、脚本、步长和精度设置；用高精度库或解析解对照，至少换一种算法复核。

## 图解

下面四张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">矩阵、微积分与数值稳定：机制链</title>
    <desc id="fig-batch-chain-desc">矩阵、微积分与数值稳定 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">矩阵、微积分与数值稳定：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">矩阵运算和微积分是量</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">化分析的骨架，但前提…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">矩阵运算和微积分是</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">量化分析的骨架，但</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">前提数、尺度和浮点</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">误差会让同一个公式</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">给出不同答案。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：矩阵把线性变换</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">写成行列结构；方阵可…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：矩阵把线性变</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">换写成行列结构；方</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">阵可逆当且仅当行列</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">式不为零，前提数衡</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">量输入的小误差会被…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设矩阵 A = [,</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">[1, 1.0001]]，行列…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设矩阵 A = [,</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">[1, 1.0001]]，行</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">列式约 0.0001，前</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">提数约 4 万。若</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">b 的第二项有…</text>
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
  <figcaption>图 1：矩阵、微积分与数值稳定的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">矩阵、微积分与数值稳定：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">矩阵、微积分与数值稳定：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，可逆不等于良态：行列式很小</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">或条件数很大时，求逆结果不可信。</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第二，相关系数高不等于必须删除变</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">量，要看经济含义和预测目标。第三…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，可逆不等于良态：行列式很小</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">或条件数很大时，求逆结果不可信。</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第二，相关系数高不等于必须删除变</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">量，要看经济含义和预测目标。第三…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 2：矩阵、微积分与数值稳定的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">矩阵、微积分与数值稳定：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">矩阵、微积分与数值稳定：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">矩阵运算和微积分是量化分</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">析的骨架，但前提数、尺度…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，可逆不等于良态：行</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">列式很小或前提数很大时…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，可逆不等于良态：行列式很小或前</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">提数很大时，求逆结果不可信。第二，相…</text>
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
  <figcaption>图 3：矩阵、微积分与数值稳定的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-028-matrices-calculus-and-numerical-stability-example-title fig-028-matrices-calculus-and-numerical-stability-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-028-matrices-calculus-and-numerical-stability-example-title">算例三行卡：近奇异矩阵：小扰动如何放大</title>
    <desc id="fig-028-matrices-calculus-and-numerical-stability-example-desc">读图路径：三行分别给出关键数字、单位和算例条件；不是市场数据。</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">算例三行卡</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">单位为文中标注；样本为本文教学假设</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">矩阵条件数</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">约 400</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">1% 行差对应的病态程度</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">右端扰动</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">0.05%</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">2.010 变为 2.011</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">解的变化</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">10%</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">y 从 1 变到 1.1</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">只看数量关系，不构成预测或投资建议</text>
  </svg>
  <figcaption>图 4：病态矩阵会把输入的小误差放大成解的大误差。单位为文中标注；样本为本文教学假设，不是市场或统计数据；只用于展示数量关系。</figcaption>
</figure>

## 练习

1. **概念辨别：** 概念辨别：矩阵可逆与数值可解是一回事吗？
2. **计算或推理：** 计算：f(x)=x² 在 x=3 处的一阶泰勒近似，预估 f(3.1) 是多少？真实值多少？
3. **适用条件：** 适用条件：回归中共线性会怎样影响系数和预测？
4. 用 100 字说明“矩阵、微积分与数值稳定”里的核心指标，必须写出分母和单位。
5. 把“矩阵与条件数”与“导数、梯度与泰勒近似”各写成一个可观察变量，并指出二者的时间差。
6. 给“尺度、共线性与浮点误差”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《矩阵、微积分与数值稳定》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《矩阵、微积分与数值稳定》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《矩阵、微积分与数值稳定》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《矩阵、微积分与数值稳定》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
11. **反事实演算。** 从《矩阵、微积分与数值稳定》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
12. **来源复核（高阶）。** 在《矩阵、微积分与数值稳定》中，核心来源[1]《SI Units》（NIST Physical Measurement Laboratory）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：RES-025 数学基础：本文的相邻主文，先读它再读本补篇。请结合《矩阵、微积分与数值稳定》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 不是。可逆只表示行列式不为零；条件数大时，输入小误差会被放大，数值解不可信。

**2.** 近似 9 + 6×0.1 = 9.6；真实 9.61，误差 0.01。

**3.** 系数方差变大、符号可能反转、单个系数不显著，但整体预测可能仍可用；解释系数时要谨慎。

**12.** 参考答案：来源[1]为 NIST Physical Measurement Laboratory 的《SI Units》（https://www.nist.gov/pml/owm/metric-si/si-units，访问日期 2026-11-21），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：RES-025 数学基础：本文的相邻主文，先读它再读本补篇。结合本文的核心内容：矩阵把线性变换写成行列结构；方阵可逆当且仅当行列式不为零，条件数衡量输入的小误差会被放大多少。 作答时还应写出边界或反例：第一，可逆不等于良态：行列式很小或条件数很大时，求逆结果不可信。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-028-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] NIST Physical Measurement Laboratory | 用于核对“矩阵、微积分与数值稳定”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [2] OpenStax, Rice University | 用于核对“矩阵、微积分与数值稳定”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [3] Cambridge University Press, 2020 | 用于核对“矩阵、微积分与数值稳定”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [4] NIST | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“National assessment for learning outcomes in Ghana, P6, English, students above mean (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“PASEC in Guinea, CP2, Mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Cambodia, grade 3, Mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Laos, grade 5, Language (minimal competency)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. National Institute of Standards and Technology. *SI Units*. NIST Physical Measurement Laboratory. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.nist.gov/pml/owm/metric-si/si-units>（访问日期：2026-11-21）
2. OpenStax. *Calculus Volume 1, 4.2 Linear Approximations and Differentials*. OpenStax, Rice University. CC BY-NC-SA 4.0 (OpenStax Calculus Volume 1). <https://openstax.org/books/calculus-volume-1/pages/4-2-linear-approximations-and-differentials>（访问日期：2026-11-21）
3. Marc Peter Deisenroth, A. Aldo Faisal and Cheng Soon Ong. *Mathematics for Machine Learning*. Cambridge University Press, 2020. © authors; free PDF, linked summary only. <https://mml-book.github.io/book/mml-book.pdf>（访问日期：2026-11-21）
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *National assessment for learning outcomes in Ghana, P6, English, students above mean (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_GHA.LEAR.TEST.P6.ENG.ABOV.MEAN>（访问日期：2026-12-19）
8. World Bank. *PASEC in Guinea, CP2, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_GIN.PASEC.CP2.MAT.MEAN>（访问日期：2026-12-19）
9. World Bank. *National assessment for learning outcomes in Cambodia, grade 3, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_KHM.LEAR.TEST.3.MAT.MEAN>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Laos, grade 5, Language (minimal competency) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_LAO.LEAR.TEST.5.LANG.MIN>（访问日期：2026-12-19）
