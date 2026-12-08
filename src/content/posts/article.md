---
title: 知乎文档转化markdown
published: 2026-12-08
pinned: false
description: 一个简明的 Markdown 博客示例。
tags: [Markdown, 文章示例]
category: 工作
licenseName: "未授权"
author: 小米粥
slug: markdown-tutorial
series: "试用期第一阶段学习"
seriesOrder: 2
---




[](https://zhuanlan.zhihu.com/p/124627581)

![ZhiHu logo](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/wechat-share-logo.39ea9ecd.png)

[关注](https://www.zhihu.com/follow)[推荐](https://www.zhihu.com/)[热榜](https://www.zhihu.com/hot)[专栏](https://www.zhihu.com/column-square)[圈子](https://www.zhihu.com/ring-feeds)[AI Works

Beta](https://www.zhihu.com/project-square)[故事](https://www.zhihu.com/fiore/h5/vip-web)

​

[直答](https://zhida.zhihu.com/)

50

消息

16

私信

[创作中心](https://www.zhihu.com/creator)

从数学发现到物理难题——分数微积分的推导与应用

首发于[新奇的理科知识](https://www.zhihu.com/column/c_1032989282365071360)

![点击打开战士的主页](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-abed1a8c04700ba7d72b45195223e0ff_l.jpg)

![从数学发现到物理难题——分数微积分的推导与应用](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-acdf458cddd93615673f4b96ef12d90f_1440w.image)

# 从数学发现到物理难题——分数微积分的推导与应用

[![TravorLZH](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-469c3c3ff0fd0ad138eb006db28527e6_l.jpg)](https://www.zhihu.com/people/travorlzh)

[TravorLZH](https://www.zhihu.com/people/travorlzh)

[​![](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-4a07bc69c4bb04444721f35b32125c75_l.png)](https://www.zhihu.com/question/510340037)

新知答主

​关注他

[收录于 · TravorLZH的杂文集](https://www.zhihu.com/column/c_1234064553111015424)

710 人赞同了该文章

## 一个神奇的发现——[迭代积分公式](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E8%BF%AD%E4%BB%A3%E7%A7%AF%E5%88%86%E5%85%AC%E5%BC%8F&zhida_source=entity)

计算加法时，为了简化同一个数与自己多次相加我们定义了乘法：

个相加a+a+⋯+a+a⏟n个a相加=n×a\underbrace{a+a+\dots+a+a}\_\text{$n$个$a$相加}=n\times a \\

同样的，为了简化一个数与自己多次相乘，我们定义了乘方：

个相乘a×a×⋯×a×a⏟n个a相乘=an\underbrace{a\times a\times\dots\times a\times a}\_\text{$n$个$a$相乘}=a^n \\

因为这些新的标记方式和新的需要，我们把乘法和[乘方运算](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E4%B9%98%E6%96%B9%E8%BF%90%E7%AE%97&zhida_source=entity)里的n扩展到了[有理数](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E6%9C%89%E7%90%86%E6%95%B0&zhida_source=entity)。其中它的特点是：

q×(pq×a)=p×a(apq)q=apq\times({p\over q}\times a)=p\times a \\ \left(a^{p\over q}\right)^q=a^p

现在我们再来看看积分是否也有类似的扩展，即

个积分∫ax⋯∫aα1⏟n个积分f(α0)dα0⋯dαn−1=?\underbrace{\int\_a^x\cdots\int\_a^{\alpha\_1}}\_\text{$n$个积分}f(\alpha\_0)\mathrm{d}\alpha\_0\cdots\mathrm{d}\alpha\_{n-1}=? \\

推导公式就好比做手工，而在有工具的帮助下，我们的手工制作会变得高效。所以，在有**引理（Lemma）**的帮助下我们的证明也会变得方便。现在我们就来看看第一个引理：

**引理1：**

若 g(t,u)g(t,u) 可积，则 ∫at∫ayg(x,y)dxdy=∫at∫xtg(x,y)dydx\int\_a^t\int\_a^yg(x,y)\mathrm{d}x\mathrm{d}y=\int\_a^t\int\_x^tg(x,y)\mathrm{d}y\mathrm{d}x

**引理1的证明：**

我们先看一下等式左侧的[二重积分](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E4%BA%8C%E9%87%8D%E7%A7%AF%E5%88%86&zhida_source=entity)区域：

![](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-20252bce9514cff3468bfb1b055dd8a5_1440w.jpg)

图片为作者原创，如有雷同纯属巧合

根据图像，我们可以进行如下的积分交换：

∫at∫ayg(x,y)dxdy=∫at∫xtg(x,y)dydx\int\_a^t\color{purple}{\int\_a^y}g(x,y)\color{purple}{\mathrm{d}x}\mathrm{d}y=\int\_a^t\color{orange}{\int\_x^t}g(x,y)\color{orange}{\mathrm{d}y}\mathrm{d}x \\

定义新的算子表示对函数进行n次积分：

个积分In[f]=∫ax⋯∫aα1⏟n个积分f(α0)dα0⋯dαn−1I^n[f]=\underbrace{\int\_a^x\cdots\int\_a^{\alpha\_1}}\_\text{$n$个积分}f(\alpha\_0)\mathrm{d}\alpha\_0\cdots\mathrm{d}\alpha\_{n-1} \\

依照定义，二阶积分算子的定义为：

I2[f]=∫ax∫auf(t)dtduI^2[f]=\int\_a^x\int\_a^uf(t)\mathrm{d}t\mathrm{d}u \\

根据我们上面得到的引理，我们可以将积分顺序改变，得到：

I2[f]=∫ax∫txf(t)dudt=∫axf(t)∫txdudt=∫axf(t)(x−t)dtI^2[f]=\int\_a^x\int\_t^xf(t)\mathrm{d}u\mathrm{d}t=\int\_a^xf(t)\int\_t^x\mathrm{d}u\mathrm{d}t=\int\_a^xf(t)(x-t)\mathrm{d}t \\

有了 I2[f]I^2[f] 简化，我们可以进而得到 I3[f]I^3[f] 和 I4[f]I^4[f] 的简化式（其中箭头部分用到了引理）：

I3[f]=I[I2[f]]=∫ax∫ayf(t)(t−y)dtdy⇒∫axf(t)∫xt(t−y)dydt=∫axf(t)[−(t−y)22]xtdt=∫axf(t)[0+(t−x)22]dt=12∫axf(t)(t−x)2dt\begin{aligned} I^3[f]=I[I^2[f]] &=\int\_a^x\int\_a^yf(t)(t-y)\mathrm{d}t\mathrm{d}y \\ &\Rightarrow\int\_a^xf(t)\int\_x^t(t-y)\mathrm{d}y\mathrm{d}t \\ &=\int\_a^xf(t)\left[-(t-y)^2\over 2\right]^t\_x\mathrm{d}t \\ &=\int\_a^xf(t)\left[0+{(t-x)^2\over2}\right]\mathrm{d}t \\ &={1\over2}\int\_a^xf(t)(t-x)^2\mathrm{d}t \end{aligned}

I4[f]=I2[I2[f]]=∫ax∫ayf(t)(y−t)dt(x−y)dy⇒∫axf(t)∫tx(x−y)(y−t)dydt=∫axf(t)[(x−y)(y−t)22|tx+12∫tx(y−t)2dt]dt=∫axf(t)[0+13⋅2(y−t)3|tx]dt=13!∫axf(t)(x−t)3dt\begin{aligned} I^4[f]=I^2[I^2[f]] &=\int\_a^x\int\_a^yf(t)(y-t)\mathrm{d}t(x-y)\mathrm{d}y \\ &\Rightarrow\int\_a^xf(t)\int\_t^x(x-y)(y-t)\mathrm{d}y\mathrm{d}t \\ &=\int\_a^xf(t)\left[\left.(x-y){(y-t)^2\over2}\right|^x\_t+{1\over2}\int\_t^x(y-t)^2\mathrm{d}t\right]\mathrm{d}t \\ &=\int\_a^xf(t)\left[0+\left.{1\over3\cdot2}(y-t)^3\right|^x\_t\right]\mathrm{d}t \\ &={1\over3!}\int\_a^xf(t)(x-t)^3\mathrm{d}t \end{aligned}

列出四次积分的公式，我们或许可以发现这样一个规律（其中 In[f](a)=0I^n[f](a)=0 ）：

In[f](x)≡In[f]=1(n−1)!∫axf(t)(x−t)n−1dtI^n[f](x)\equiv I^n[f]={1\over(n-1)!}\int\_a^xf(t)(x-t)^{n-1}\mathrm{d}t \\

现在我们就用数学归纳的方式来证明一下我们的猜想：

我们已知 I[f],I2[f],I3[f],I4[f]I[f],I^2[f],I^3[f],I^4[f] 均能用上述公式来表示，所以省略数学归纳的第一部分，现在我们只需要完成数学归纳的第二部分，即说明I[Ik[f]]=Ik+1[f]I[I^k[f]]=I^{k+1}[f] ：

I[Ik[f]]=∫axIk[f]dy=1(k−1)!∫ax∫ayf(t)(y−t)kdtdy⇒1(k−1)!∫axf(t)∫tx(y−t)k−1dydt=1(k−1)!∫axf(t)(y−t)kk|txdt=1k(k−1)!∫axf(t)(x−t)kdt=1[(k+1)−1]!∫axf(t)(x−t)(k+1)−1dt=Ik+1[f]\begin{aligned} I[I^k[f]]=\int\_a^xI^k[f]\mathrm{d}y &={1\over(k-1)!}\int\_a^x\int\_a^yf(t)(y-t)^k\mathrm{d}t\mathrm{d}y \\ &\Rightarrow{1\over(k-1)!}\int\_a^xf(t)\int\_t^x(y-t)^{k-1}\mathrm{d}y\mathrm{d}t \\ &={1\over(k-1)!}\int\_a^xf(t)\left.(y-t)^k\over k\right|^x\_t\mathrm{d}t \\ &={1\over k(k-1)!}\int\_a^xf(t)(x-t)^k\mathrm{d}t \\ &={1\over[(k+1)-1]!}\int\_a^xf(t)(x-t)^{(k+1)-1}\mathrm{d}t \\ &=I^{k+1}[f] \end{aligned}

根据数学归纳，我们得知 In[f]=1(n−1)!∫axf(t)(x−t)n−1dtI^n[f]={1\over(n-1)!}\int\_a^xf(t)(x-t)^{n-1}\mathrm{d}t 对所有 n∈Z+n\in\mathbb{Z}^+ 均成立我本来是出于好奇心推导出了这个等式，然而没想到[柯西](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E6%9F%AF%E8%A5%BF&zhida_source=entity)在几百年前就把它推导出来了，所以这个结论又叫做**[柯西迭代积分公式](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E6%9F%AF%E8%A5%BF%E8%BF%AD%E4%BB%A3%E7%A7%AF%E5%88%86%E5%85%AC%E5%BC%8F&zhida_source=entity)（Cauchy formula for repeated [integration](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=integration&zhida_source=entity)）**。

如同乘法和乘方，我们可以试着把这个公式从正整数推广到[正有理数](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E6%AD%A3%E6%9C%89%E7%90%86%E6%95%B0&zhida_source=entity)，我们知道Gamma函数常用于拓展阶乘，所以我们不妨再用Gamma函数改写一下这个公式：

Iα[f]=1Γ(α)∫axf(t)(x−t)α−1dtI^\alpha[f]={1\over\Gamma(\alpha)}\int\_a^xf(t)(x-t)^{\alpha-1}\mathrm{d}t \\

于是我们就得到了**[Riemann-Liouville积分](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=Riemann-Liouville%E7%A7%AF%E5%88%86&zhida_source=entity)**。

## 利用迭代积分公式计算[分数阶积分](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E5%88%86%E6%95%B0%E9%98%B6%E7%A7%AF%E5%88%86&zhida_source=entity)

现在我们可以用上述公式来算函数的分数阶积分。比如我们可以试着算一下 f(x)=1f(x)=1 的[半阶](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E5%8D%8A%E9%98%B6&zhida_source=entity)积分 g(x)≡I1/2[f]g(x)\equiv I^{1/2}[f] 。由于一个函数的不定积分有无穷个，所以我们设定初始条件 g(0)=0g(0)=0 ，则使得迭代积分公式中的a=0。最后，我们得到：

g(x)=I1/2[f]=1Γ(1/2)∫0xf(t)(x−t)−1/2dt=1Γ(1/2)∫0x(x−t)−1/2dt(f(x)=1)=1Γ(1/2)[−2(x−t)1/2]0x=2xΓ(1/2)\begin{aligned} g(x)=I^{1/2}[f]&={1\over\Gamma(1/2)}\int\_0^xf(t)(x-t)^{-1/2}\mathrm{d}t \\ &={1\over\Gamma(1/2)}\int\_0^x(x-t)^{-1/2}\mathrm{d}t\quad\quad(f(x)=1) \\ &={1\over\Gamma(1/2)}\left[-2(x-t)^{1/2}\right]^x\_0 \\ &={2\sqrt{x}\over\Gamma(1/2)} \end{aligned}

现在我们根据[欧拉余元公式](https://zhuanlan.zhihu.com/p/114595109)，我们知道 Γ(1/2)=π\Gamma(1/2)=\sqrt\pi ，所以结果为 g(x)=2xπg(x)=2\sqrt{x\over\pi} 。

## 利用迭代积分公式计算[分数阶导数](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E5%88%86%E6%95%B0%E9%98%B6%E5%AF%BC%E6%95%B0&zhida_source=entity)

因为 D1/2=D−(1/2)+1=I1/2DD^{1/2}=D^{-(1/2)+1}=I^{1/2}D 。由于x的导数是1，所以x的[半阶导数](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E5%8D%8A%E9%98%B6%E5%AF%BC%E6%95%B0&zhida_source=entity)就等价于1的半阶积分。这意味着：

D1/2[x]=I1/2[1]=2xπD^{1/2}[x]=I^{1/2}[1]=2\sqrt{\frac x\pi}\\

如同我们最初接触分数、无理数、复数，我们只有知道[分数阶微积分](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E5%88%86%E6%95%B0%E9%98%B6%E5%BE%AE%E7%A7%AF%E5%88%86&zhida_source=entity)的应用，才能够对它进行深刻的理解。下面我们就来看一看**等时降落问题（Tautochrone problem）**。

---

## 分数阶微积分的应用——等时降落问题（Tautochrone problem）

![动图封面](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-c7d43aee2176d4c7460a04b0870a651b_b.jpg)

等时降落问题示意图（维基百科）

等时降落问题，即找到一个曲线，使得物体放置在曲线中任意位置开始降落的时间均相同。现在我们可以再将这个问题变成微分方程。由于是[曲线运动](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E6%9B%B2%E7%BA%BF%E8%BF%90%E5%8A%A8&zhida_source=entity)，直接使用[笛卡尔坐标系](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E7%AC%9B%E5%8D%A1%E5%B0%94%E5%9D%90%E6%A0%87%E7%B3%BB&zhida_source=entity)会遇到约束等复杂的问题，所以我们设[广义坐标](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E5%B9%BF%E4%B9%89%E5%9D%90%E6%A0%87&zhida_source=entity)s来描述物体当前位置到终点y=0间曲线的弧长。自然而然，我们得到 s˙≡dsdt\dot{s}\equiv{\mathrm{d}s\over\mathrm{d}t} 为物体的瞬时速度。根据（理想状态下）[机械能守恒](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E6%9C%BA%E6%A2%B0%E8%83%BD%E5%AE%88%E6%81%92&zhida_source=entity)，我们知道物体的动能和势能满足如下方程（其中 y0y\_0 为物体的初始纵坐标， y=y(t)y=y(t) 为物体的当前纵坐标）：

12ms˙2+mgy=mgy0{1\over2}m\dot{s}^2+mgy=mgy\_0 \\

现在我们求解方程，得到 s˙=−2gy0−y{\dot{s}}=-\sqrt{2g}\sqrt{y\_0-y} （使用负号是因为物体在下降时s在减少），现在我们要说明物体的降落时间总是为常数，即我们从 y=y0y=y\_0 到 y=0y=0 时物体降落的时间恒为 TT ，则我们可以列出一下等式：

T=∫y=y0y=0dt=∫y00dtdsdsdydyT=\int\_{y=y\_0}^{y=0}\mathrm{d}t=\int\_{y\_0}^0{\mathrm{d}t\over\mathrm{d}s}{\mathrm{d}s\over\mathrm{d}y}\mathrm{d}y \\

如果我们现在把 dtds=1s˙=−12g(y0−y)−1/2{\mathrm{d}t\over\mathrm{d}s}={1\over\dot{s}}=-{1\over\sqrt{2g}}(y\_0-y)^{-1/2} 代入原式，就可以得到著名的**[阿贝尔积分方程](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E9%98%BF%E8%B4%9D%E5%B0%94%E7%A7%AF%E5%88%86%E6%96%B9%E7%A8%8B&zhida_source=entity)（Abel integral equation）**：

T=−∫y00(y0−y)−1/22gdsdydy2gT=∫0y0(y0−y)1/2−1dsdydy\begin{aligned} T&=-\int\_{y\_0}^0{(y\_0-y)^{-1/2}\over\sqrt{2g}}{\mathrm{d}s\over\mathrm{d}y}\mathrm{d}y \\ \sqrt{2g}T&=\int\_0^{y\_0}(y\_0-y)^{1/2-1}{\mathrm{d}s\over\mathrm{d}y}\mathrm{d}y \end{aligned} \\

现在我们再把分数阶积分的公式放下来对比一下：

Iα[f]=1Γ(α)∫axf(t)(x−t)α−1dtI^\alpha[f]={1\over\Gamma(\alpha)}\int\_a^xf(t)(x-t)^{\alpha-1}\mathrm{d}t \\

可以发现等式右侧可以利用积分算子改写成：

2gT=Γ(1/2)I1/2[dsdy]\sqrt{2g}T=\Gamma(1/2)I^{1/2}\left[\mathrm{d}s\over\mathrm{d}y\right] \\

现在我们对等式两侧对y求半积分，得到：

I1/2[2gT]=Γ(1/2)I[dsdy]2gT⋅I1/2[1](y0)=Γ(1/2)⋅s(y0)\begin{aligned} I^{1/2}[\sqrt{2g}T]&=\Gamma(1/2)I\left[\mathrm{d}s\over\mathrm{d}y\right] \\ \sqrt{2g}T\cdot I^{1/2}[1](y\_0)&=\Gamma(1/2)\cdot s(y\_0) \end{aligned} \\

现在我们展开等式左侧：

2gT⋅I1/2[1]=2gTΓ(1/2)∫0y0(y0−y)1/2−1dy=2gTΓ(1/2)[−2(y0−y)1/2]0y0=22gy0TΓ(1/2)\begin{aligned} \sqrt{2g}T\cdot I^{1/2}[1] &={\sqrt{2g}T\over\Gamma(1/2)}\int\_0^{y\_0}(y\_0-y)^{1/2-1}\mathrm{d}y \\ &={\sqrt{2g}T\over\Gamma(1/2)}\left[-2(y\_0-y)^{1/2}\right]\_0^{y\_0} \\ &={2\sqrt{2gy\_0}T\over\Gamma(1/2)} \end{aligned}

代入到原来的方程，得到：

22gy0TΓ(1/2)=Γ(1/2)⋅s(y0){2\sqrt{2gy\_0}T\over\Gamma(1/2)}=\Gamma(1/2)\cdot s(y\_0) \\

根据Gamma函数对性质，我们知道 Γ(1/2)=π\Gamma(1/2)=\sqrt\pi ，于是原式进而简化：

s(y0)=22gy0Tπ⇒s(y)=22gyTπs(y\_0)={2\sqrt{2gy\_0}T\over\pi}\Rightarrow s(y)={2\sqrt{2gy}T\over\pi} \\

现在我们让s对y求导，得到

dsdy=2gTπ1y(dsdy)2=2gT2π2y\begin{aligned} {\mathrm{d}s\over\mathrm{d}y}&={\sqrt{2g}T\over\pi}{1\over\sqrt{y}} \\ \left(\mathrm{d}s\over\mathrm{d}y\right)^2&={2gT^2\over\pi^2y} \end{aligned} \\

根据[弧微分公式](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E5%BC%A7%E5%BE%AE%E5%88%86%E5%85%AC%E5%BC%8F&zhida_source=entity) ds2=dx2+dy2\mathrm{d}s^2=\mathrm{d}x^2+\mathrm{d}y^2 ，我们可以改写等式左侧：

1+(dxdy)2=2gT2π2y1+\left(\mathrm{d}x\over\mathrm{d}y\right)^2={2gT^2\over\pi^2y} \\

设 b=2gT2π2b={2gT^2\over\pi^2} ，则我们可以得到一个微分方程：

1+(dxdy)2=bydxdy=±by−1\begin{aligned} 1+\left(\mathrm{d}x\over\mathrm{d}y\right)^2&={b\over y} \\ {\mathrm{d}x\over\mathrm{d}y}&=\pm\sqrt{{b\over y}-1} \end{aligned} \\

我们发现这个方程是一个[可分离变量的微分方程](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E5%8F%AF%E5%88%86%E7%A6%BB%E5%8F%98%E9%87%8F%E7%9A%84%E5%BE%AE%E5%88%86%E6%96%B9%E7%A8%8B&zhida_source=entity)，所以我们直接对两侧积分：

∫dx=±∫by−1dy\int\mathrm{d}x=\pm\int\sqrt{{b\over y}-1}\mathrm{d}y \\

现在换元 by=csc2⁡θ⇒y=bsin2⁡θ{b\over y}=\csc^2\theta\Rightarrow y=b\sin^2\theta ，则 dy=2bsin⁡θcos⁡θdθ\mathrm{d}y=2b\sin\theta\cos\theta\mathrm{d}\theta 。原式变成：

x=±2b∫cot2⁡θ⏟dx/dysin⁡θcos⁡θdθ=±2b∫cos2⁡θdθ=±2b∫2+2cos⁡2θ4dθ=±b2(2θ+sin⁡2θ)+A\begin{aligned} x&=\pm2b\int\underbrace{\sqrt{\cot^2\theta}}\_{\mathrm{d}x/\mathrm{d}y}\sin\theta\cos\theta\mathrm{d}\theta \\ &=\pm2b\int\cos^2\theta\mathrm{d}\theta \\ &=\pm2b\int{2+2\cos2\theta\over4}\mathrm{d}\theta \\ &=\pm{b\over2}(2\theta+\sin2\theta)+A \end{aligned}

为了符号方便，我们设 ϕ=2θ,R=±b2\phi=2\theta,R=\pm{b\over2} 则原式被简化成下述等式 ：

x=R(ϕ+sin⁡ϕ)+Ax=R(\phi+\sin\phi)+A \\

现在我们已经求出x了，利用 dxdy=±cot⁡(ϕ/2){\mathrm{d}x\over\mathrm{d}y}=\pm\cot(\phi/2) 以及 dxdϕ=R(1+cos⁡ϕ){\mathrm{d}x\over\mathrm{d}\phi}=R(1+\cos\phi) ，得到y的表达式：

dydϕ=dydxdxdϕ=±Rtan⁡(ϕ/2)(1+cos⁡ϕ){\mathrm{d}y\over\mathrm{d}\phi}={\mathrm{d}y\over\mathrm{d}x}{\mathrm{d}x\over\mathrm{d}\phi}=\pm R\tan(\phi/2)(1+\cos\phi) \\

利用[半角公式](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E5%8D%8A%E8%A7%92%E5%85%AC%E5%BC%8F&zhida_source=entity) tan⁡(ϕ/2)=1−cos⁡ϕsin⁡ϕ\tan(\phi/2)={1-\cos\phi\over\sin\phi} ，我们得到

dydϕ=±R⋅1−cos2⁡ϕsin⁡ϕ=±Rsin⁡ϕ{\mathrm{d}y\over\mathrm{d}\phi}=\pm R\cdot{1-\cos^2\phi\over\sin\phi}=\pm R\sin\phi \\

两侧积分，得 y=±Rcos⁡ϕ+By=\pm R\cos\phi+B ，把x和y摆在一起，我们得到了**[等时曲线](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E7%AD%89%E6%97%B6%E6%9B%B2%E7%BA%BF&zhida_source=entity)（Tautochrone）**的[参数方程](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E5%8F%82%E6%95%B0%E6%96%B9%E7%A8%8B&zhida_source=entity)：

{x=R(ϕ+sin⁡ϕ)+Ay=±Rcos⁡ϕ+B\left\{ \begin{aligned} x&=R(\phi+\sin\phi)+A \\ y&=\pm R\cos\phi+B \end{aligned} \\ \right.

我们可以仔细观察一下，这个参数方程和**[摆线](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E6%91%86%E7%BA%BF&zhida_source=entity)（Cycloid）**的参数方程等价，所以摆线不仅是**[最速降线问题](https://zhida.zhihu.com/search?content_id=115825250&content_type=Article&match_order=1&q=%E6%9C%80%E9%80%9F%E9%99%8D%E7%BA%BF%E9%97%AE%E9%A2%98&zhida_source=entity)（Brachistochrone problem）**的解还是等时降落问题的解。

---

## 总结

在本篇文章中，我们对加法、乘法、乘方对拓展进行了总结，使我们能够进一步对积分进行拓展。其中我们发现了一个对于全体正整数成立的迭代积分公式：

In[f]=1(n−1)!∫axf(t)(x−t)n−1dtI^n[f]={1\over(n-1)!}\int\_a^xf(t)(x-t)^{n-1}\mathrm{d}t \\

并如同拓展加法、乘法、乘方，我们将迭代积分拓展到了实数域，让我们能够计算函数的分数阶积分。又因为积分和求导互为逆运算，我们也可以利用迭代积分公式来计算分数阶导数。最后，我们又展开分析了分数阶微积分的应用，从而加强了我们对分数阶导数的理解。

我们最后探讨的等时降落问题中，提到了**摆线**和**最速降线问题**。而这两个点又够我写一篇新的文章，敬请期待下一部——《摆线的那些事儿——数学界的大型装逼事件》

送礼物

还没有人送礼物，鼓励一下作者吧

[所属专栏 · 2026-02-09 14:54 更新](https://zhuanlan.zhihu.com/c_1234064553111015424)

[![](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-b5ad9089edcb9e24c8b8e798ac22e432_720w.jpg)

TravorLZH的杂文集

![](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-469c3c3ff0fd0ad138eb006db28527e6_l(1).jpg)

TravorLZH

​![](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-4a07bc69c4bb04444721f35b32125c75_l(1).png)

新知答主

102 篇内容 · 21390 赞同](https://zhuanlan.zhihu.com/c_1234064553111015424)订阅

[最热内容 ·

请问 e^π 和 π^e 哪个大？](https://zhuanlan.zhihu.com/c_1234064553111015424)

编辑于 2022-11-08 22:14・英国

[微积分](https://www.zhihu.com/topic/19558728)

[高等数学](https://www.zhihu.com/topic/19612131)

[最速降线问题](https://www.zhihu.com/topic/20648843)

[字节自研大模型，豆包大模型特惠来袭！

多模态理解能力，一流的GUI操作能力，日均tokens使用量超180万亿，新用户仅需40元，即享约800万tokens查看详情多模态理解能力，一流的GUI操作能力，日均tokens使用量超180万亿，新用户仅需40元，即享约800万tokens 查看详情

![用户头像](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-43be24a3ba2b2ec7fcd9af441d1b12e6_xl.webp)

火山引擎的广告](https://www.volcengine.com/activity/ark?utm_source=7&utm_medium=zhihu&utm_term=vg_zhihu_libao_webtw_dmx19k9&utm_campaign=0&utm_content=dbdmx_19k9&spu=biz%3D0%26ci%3D3665550%26si%3D83fbda4d-1fc4-4568-9b54-7fe7b4c44871%26ts%3D1796741933%26zid%3D1629)

​赞同 710​​52 条评论​1440 ​219

​分享

​申请转载​

​

![](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-abed1a8c04700ba7d72b45195223e0ff_l.jpg)

理性发言，友善互动

52 条评论

默认

最新

[![数学之星](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-59b352792e35c1666cf532b14f054623_l.jpg)](https://www.zhihu.com/people/a9174fb6e22f73d36f07dd92ce16a648)

[数学之星](https://www.zhihu.com/people/a9174fb6e22f73d36f07dd92ce16a648)

其实完全可以用[拉氏变换](https://www.zhihu.com/search?comment_id=896420004&comment_type=COMMENT&content_id=115825250&content_type=article&q=%E6%8B%89%E6%B0%8F%E5%8F%98%E6%8D%A2&request_click_id=0545e267-4265-408c-a9fa-d27e89d3d712&search_source=CommentEntity)来定义

2020-04-05

​回复​9

[![TravorLZH](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-469c3c3ff0fd0ad138eb006db28527e6_l(2).jpg)](https://www.zhihu.com/people/0e0609e04f0c063424ecfaaddb99f409)

[TravorLZH](https://www.zhihu.com/people/0e0609e04f0c063424ecfaaddb99f409)

作者​![](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-4a07bc69c4bb04444721f35b32125c75_l.png)

本来我也想用[卷积定理](https://www.zhihu.com/search?comment_id=897158589&comment_type=COMMENT&content_id=115825250&content_type=article&parent_comment_id=896420004&q=%E5%8D%B7%E7%A7%AF%E5%AE%9A%E7%90%86&request_click_id=0545e267-4265-408c-a9fa-d27e89d3d712&search_source=CommentEntity)骚操作的，但是我已经在之前其它文章里用过卷积定理了，所以这次打算用点别的

2020-04-06

​回复​8

[![Neo.G](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-f39134905f90984914ec21cd0ddb8d3c_l.jpg)](https://www.zhihu.com/people/7b7675d86c77a17a029125028cf00ceb)

[Neo.G](https://www.zhihu.com/people/7b7675d86c77a17a029125028cf00ceb)

我倒是知道分数阶的微分方程， 貌似很多人研究这个。只见过从Fourier角度的定义

2020-04-05

​回复​7

展开其他 1 条回复​

[![电力小王子](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-0e71998af7ecc85570308ec215e74c69_l.jpg)](https://www.zhihu.com/people/96d9151e09e65fa7d6733ccd80ba8b54)

[电力小王子](https://www.zhihu.com/people/96d9151e09e65fa7d6733ccd80ba8b54)

高一小朋友？？？![[惊讶]](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-0d9811a7961c96d84ee6946692a37469.png)![[惊讶]](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-0d9811a7961c96d84ee6946692a37469.png)![[惊讶]](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-0d9811a7961c96d84ee6946692a37469.png)

2020-09-11

​回复​4

[![沈环宇](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/b3de08415_l.jpg)](https://www.zhihu.com/people/5a1d36277ed1d0fc8fa1ee9a67da2e77)

[沈环宇](https://www.zhihu.com/people/5a1d36277ed1d0fc8fa1ee9a67da2e77)

数学上貌似有分数阶微积分，跟你的定义是相容的吗？

2020-04-05

​回复​3

[![TravorLZH](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-469c3c3ff0fd0ad138eb006db28527e6_l(3).jpg)](https://www.zhihu.com/people/0e0609e04f0c063424ecfaaddb99f409)

[TravorLZH](https://www.zhihu.com/people/0e0609e04f0c063424ecfaaddb99f409)

作者​![](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-4a07bc69c4bb04444721f35b32125c75_l.png)

Riemann-Liouville积分就是分数阶导数的一种定义

2020-04-06

​回复​5

展开其他 2 条回复​

[![星空浩淼](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-abed1a8c04700ba7d72b45195223e0ff_l(1).jpg)](https://www.zhihu.com/people/f0a72230ffcb3107543571e3cbd2430d)

[星空浩淼](https://www.zhihu.com/people/f0a72230ffcb3107543571e3cbd2430d)

[分数阶微积分](https://www.zhihu.com/search?comment_id=10579383774&comment_type=COMMENT&content_id=115825250&content_type=article&q=%E5%88%86%E6%95%B0%E9%98%B6%E5%BE%AE%E7%A7%AF%E5%88%86&request_click_id=0545e267-4265-408c-a9fa-d27e89d3d712&search_source=CommentEntity)最大的问题是存在不一致性。存在多种定义，各种定义彼此不完全等价，各种定义存在各自的问题，都是顾得了这样就顾不了那样。我怀疑分数阶微积分最终是一门伪科学，尽管历史上有那么多大牛研究过

2023-06-05

​回复​2

[![够立小激](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-518f4a791b18b2c40829e4d67d708afd_l.jpg)](https://www.zhihu.com/people/a74ca17521a1721a41d5b93f37bab978)

[够立小激](https://www.zhihu.com/people/a74ca17521a1721a41d5b93f37bab978)

前不久还在研究[分数微积分](https://www.zhihu.com/search?comment_id=10373826334&comment_type=COMMENT&content_id=115825250&content_type=article&q=%E5%88%86%E6%95%B0%E5%BE%AE%E7%A7%AF%E5%88%86&request_click_id=0545e267-4265-408c-a9fa-d27e89d3d712&search_source=CommentEntity)，没想到是柯西搞得

2022-12-04

​回复​1

[![rongtao](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-d477e12d8eccf1322a5d5f49a1281a21_l.jpg)](https://www.zhihu.com/people/1f3769ca66dbd00f0ca5552c1347f39f)

[rongtao](https://www.zhihu.com/people/1f3769ca66dbd00f0ca5552c1347f39f)

内外、平摆线的性质的确很有趣—包括那个最速降线（也属于摆线）—期待你的下一篇！🤗

2020-04-05

​回复​3

展开其他 1 条回复​

[![啥都不懂的小韭菜](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-71bd9d51ea5c7510b44565cbda7a9948_l.jpg)](https://www.zhihu.com/people/96920103abf41f00f589c710210132ac)

[啥都不懂的小韭菜](https://www.zhihu.com/people/96920103abf41f00f589c710210132ac)

第3个式子的p要改成q![[看看你]](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-4e4870fc6e57bb76e7e5924375cb20b6.png)

2020-05-06

​回复​2

[![TravorLZH](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-469c3c3ff0fd0ad138eb006db28527e6_l(4).jpg)](https://www.zhihu.com/people/0e0609e04f0c063424ecfaaddb99f409)

[TravorLZH](https://www.zhihu.com/people/0e0609e04f0c063424ecfaaddb99f409)

作者​![](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-4a07bc69c4bb04444721f35b32125c75_l.png)

感谢指正

2020-05-06

​回复​1

[![momo](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-b1adbb216ea7a74f2a1936b269f1dde8_l.jpg)](https://www.zhihu.com/people/97c6db245770b549d482fc682ea66a31)

[momo](https://www.zhihu.com/people/97c6db245770b549d482fc682ea66a31)

膜高一

2020-04-05

​回复​2

展开其他 1 条回复​

[![crolise](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-abed1a8c04700ba7d72b45195223e0ff_l(2).jpg)](https://www.zhihu.com/people/4bbcb690aae4b6d6602971b09de75610)

[crolise](https://www.zhihu.com/people/4bbcb690aae4b6d6602971b09de75610)

为什么可以交换积分次序？

2021-07-04

​回复​1

[![TravorLZH](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-469c3c3ff0fd0ad138eb006db28527e6_l(2).jpg)](https://www.zhihu.com/people/0e0609e04f0c063424ecfaaddb99f409)

[TravorLZH](https://www.zhihu.com/people/0e0609e04f0c063424ecfaaddb99f409)

作者​![](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-4a07bc69c4bb04444721f35b32125c75_l.png)

Fubini定理（我这里假设文中出现的函数连续）

2021-07-04

​回复​3

展开其他 1 条回复​

点击查看全部评论

![](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-abed1a8c04700ba7d72b45195223e0ff_l.jpg)

理性发言，友善互动

关于作者

[![TravorLZH](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-469c3c3ff0fd0ad138eb006db28527e6_l.jpg)](https://www.zhihu.com/people/travorlzh)

[TravorLZH](https://www.zhihu.com/people/travorlzh)

瞌睡家
GitHub: https://github.com/TravorLZH
个人博客：https://travorlzh.github.io/

​

[zdr0](https://www.zhihu.com/people/sai-27-16)、[Fiddie](https://www.zhihu.com/people/RealFiddie) 也关注了他

[回答

**988**](https://www.zhihu.com/people/travorlzh/answers)[文章

**172**](https://www.zhihu.com/people/travorlzh/posts)[关注者

**85,510**](https://www.zhihu.com/people/travorlzh/followers)

​关注他​发私信

大家都在搜

换一换

[特朗普回应华人厨师被殴身亡649 万](https://www.zhihu.com/search?q=%E7%89%B9%E6%9C%97%E6%99%AE%E5%9B%9E%E5%BA%94%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E8%A2%AB%E6%AE%B4%E8%BA%AB%E4%BA%A1&search_source=Trending&utm_content=search_hot&utm_medium=organic&utm_source=zhihu&type=content&request_click_id=863e2831-da0d-4a8b-9eae-ac1d95c2745d)热

[福建隧道火灾致26死417 万](https://www.zhihu.com/search?q=%E7%A6%8F%E5%BB%BA%E9%9A%A7%E9%81%93%E7%81%AB%E7%81%BE%E8%87%B426%E6%AD%BB&search_source=Trending&utm_content=search_hot&utm_medium=organic&utm_source=zhihu&type=content&request_click_id=863e2831-da0d-4a8b-9eae-ac1d95c2745d)热

[黄仁勋安全许可已被撤销366 万](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E5%AE%89%E5%85%A8%E8%AE%B8%E5%8F%AF%E5%B7%B2%E8%A2%AB%E6%92%A4%E9%94%80&search_source=Trending&utm_content=search_hot&utm_medium=organic&utm_source=zhihu&type=content&request_click_id=863e2831-da0d-4a8b-9eae-ac1d95c2745d)热

[饶毅个人公众号被禁止关注315 万](https://www.zhihu.com/search?q=%E9%A5%B6%E6%AF%85%E4%B8%AA%E4%BA%BA%E5%85%AC%E4%BC%97%E5%8F%B7%E8%A2%AB%E7%A6%81%E6%AD%A2%E5%85%B3%E6%B3%A8&search_source=Trending&utm_content=search_hot&utm_medium=organic&utm_source=zhihu&type=content&request_click_id=863e2831-da0d-4a8b-9eae-ac1d95c2745d)热

[中科院通报中国天眼付费参观306 万](https://www.zhihu.com/search?q=%E4%B8%AD%E7%A7%91%E9%99%A2%E9%80%9A%E6%8A%A5%E4%B8%AD%E5%9B%BD%E5%A4%A9%E7%9C%BC%E4%BB%98%E8%B4%B9%E5%8F%82%E8%A7%82&search_source=Trending&utm_content=search_hot&utm_medium=organic&utm_source=zhihu&type=content&request_click_id=863e2831-da0d-4a8b-9eae-ac1d95c2745d)热

[曝纽约法官安慰17岁杀人嫌犯300 万](https://www.zhihu.com/search?q=%E6%9B%9D%E7%BA%BD%E7%BA%A6%E6%B3%95%E5%AE%98%E5%AE%89%E6%85%B017%E5%B2%81%E6%9D%80%E4%BA%BA%E5%AB%8C%E7%8A%AF&search_source=Trending&utm_content=search_hot&utm_medium=organic&utm_source=zhihu&type=content&request_click_id=863e2831-da0d-4a8b-9eae-ac1d95c2745d)热

[Key社创作者麻枝准离世296 万](https://www.zhihu.com/search?q=Key%E7%A4%BE%E5%88%9B%E4%BD%9C%E8%80%85%E9%BA%BB%E6%9E%9D%E5%87%86%E7%A6%BB%E4%B8%96&search_source=Trending&utm_content=search_hot&utm_medium=organic&utm_source=zhihu&type=content&request_click_id=863e2831-da0d-4a8b-9eae-ac1d95c2745d)热

[官方回应学生盛2碗米饭被批违纪294 万](https://www.zhihu.com/search?q=%E5%AE%98%E6%96%B9%E5%9B%9E%E5%BA%94%E5%AD%A6%E7%94%9F%E7%9B%9B2%E7%A2%97%E7%B1%B3%E9%A5%AD%E8%A2%AB%E6%89%B9%E8%BF%9D%E7%BA%AA&search_source=Trending&utm_content=search_hot&utm_medium=organic&utm_source=zhihu&type=content&request_click_id=863e2831-da0d-4a8b-9eae-ac1d95c2745d)热

[政治局定调2027经济工作293 万](https://www.zhihu.com/search?q=%E6%94%BF%E6%B2%BB%E5%B1%80%E5%AE%9A%E8%B0%832027%E7%BB%8F%E6%B5%8E%E5%B7%A5%E4%BD%9C&search_source=Trending&utm_content=search_hot&utm_medium=organic&utm_source=zhihu&type=content&request_click_id=863e2831-da0d-4a8b-9eae-ac1d95c2745d)热

[美空军准将现身珠海航展293 万](https://www.zhihu.com/search?q=%E7%BE%8E%E7%A9%BA%E5%86%9B%E5%87%86%E5%B0%86%E7%8E%B0%E8%BA%AB%E7%8F%A0%E6%B5%B7%E8%88%AA%E5%B1%95&search_source=Trending&utm_content=search_hot&utm_medium=organic&utm_source=zhihu&type=content&request_click_id=863e2831-da0d-4a8b-9eae-ac1d95c2745d)新

### 推荐阅读

[![数学的艺术 —— 某类复杂积分的运算](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-7b048bb7cc30faecd4327a7d037b00b1_250x0.jpg)

# 数学的艺术 —— 某类复杂积分的运算

Jaysny](https://zhuanlan.zhihu.com/p/473603822)[# 实分析习题整理 （#3 微分与积分）

定理1.1 f 在 \[{{\mathbb{R}}^{d}}\] 上可积，则 (i) {{f}^{\*}} 可测 (ii) a.e. x , {{f}^{\*}}(x)&lt;\infty (iii) 对所有 \alpha &gt;0 ， {{f}^{\*}} 满足 m\left( \left\{ x\in {{\mathb…

Lucas发表于我的实分析...](https://zhuanlan.zhihu.com/p/500938233)[![用同济高数方法计算来源于物理的积分](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-caf268ded092eb9317be9696eadc0d1e_250x0.jpg)

# 用同济高数方法计算来源于物理的积分

柯西永远爱你](https://zhuanlan.zhihu.com/p/1919505291487184375)[![微积分每日一题1-245：利用数学归纳法证明递推方程组数列极限（必做好题）](./(16 封私信 _ 50 条消息) 从数学发现到物理难题——分数微积分的推导与应用 - 知乎_files/v2-47c94ab77590941ab5db54ca4feef536_250x0.jpg)

# 微积分每日一题1-245：利用数学归纳法证明递推方程组数列极限（必做好题）

MathH...发表于微积分每日...](https://zhuanlan.zhihu.com/p/662183001)

*想来知乎工作？请发送邮件到 jobs@zhihu.com*