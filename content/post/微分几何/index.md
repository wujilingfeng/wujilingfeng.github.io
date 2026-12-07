+++
author = 'libo'
date = '2025-08-15T17:15:58+08:00'
math= true
draft = false
image = "image.png"
title = '微分几何'

+++

微分几何笔记

<!--more-->

### 经典微分几何
#### 定理1

对正则曲线 $r(t)$，弧长满足 $ds=\|r'(t)\|\,dt$。因此，若 $\|r'(t)\|=1$，参数 $t$ 与正向弧长只差一个常数。下文未加说明时均以弧长 $s$ 为参数。

#### 有向正则曲线

取三次连续可微的曲线 $r$，并要求 $r'(t)\ne0$。

#### 曲线的主法向量

沿弧长参数有 $\kappa(s)=\|r''(s)\|$。在 $\kappa>0$ 的区间上，单位主法向量为 $\beta=r''/\kappa$。

#### Frenet 标架与挠率

记 $\alpha=r'$ 为单位切向量，$\gamma=\alpha\times\beta$ 为副法向量。标架 $(\alpha,\beta,\gamma)$ 的有符号挠率由 $\gamma'=-\tau\beta$ 确定，因此 $\|\gamma'\|=|\tau|$。

#### Frenet 矩阵

$$
\left(\begin{matrix}
\alpha'\\
\beta'\\
\gamma'
\end{matrix}\right)=\left(\begin{matrix}
0&\kappa&0\\
-\kappa&0&\tau\\
0&-\tau&0
\end{matrix}\right)\left(\begin{matrix}
\alpha\\
\beta\\
\gamma
\end{matrix}\right)
$$

正交标架的微分矩阵是反对称矩阵。事实上，由 $A^TA=I$ 得 $(dA)^TA+A^T dA=0$，所以 $A^T dA$ 反对称。

#### 曲线基本定理
给定曲率 $\kappa(s)>0$ 与挠率 $\tau(s)$，将上面的 Frenet 系数矩阵记为 $F(s)$。标架满足

$$
d\left(\begin{matrix}
\alpha\\
\beta\\
\gamma
\end{matrix}\right)=F\left(\begin{matrix}
\alpha\\
\beta\\
\gamma
\end{matrix}\right)ds
$$

给定初始正交标架，线性常微分方程唯一确定整个标架。再对 $r'=\alpha$ 积分，便得到曲线。改变初始点和初始定向标架，只会给曲线施加平移和旋转。

#### 隐函数定理

设 $F(u,v)=0$ 是 $n$ 个连续可微的方程，其中 $u\in\mathbb R^n$、$v\in\mathbb R^{m-n}$。若在解 $(u_0,v_0)$ 处，关于 $u$ 的雅可比矩阵 $D_uF$ 可逆，则在该点附近存在唯一的可微函数 $u=g(v)$ 且 $g(v_0)=u_0$。对恒等式 $F(g(v),v)=0$ 求导，可得

$$
Dg(v)=-[D_uF(g(v),v)]^{-1}D_vF(g(v),v).
$$

#### 正则曲面

曲面$r\left(u,v\right)$的$r_{u}$和$r_{v}$线性无关[^1]

#### 曲面的第一基本形式

第一基本形式在局部坐标下的矩阵为

$$
\left(\begin{matrix}
E&F\\
F&G
\end{matrix}\right)
$$

对应的线元为 $ds^2=E\,du^2+2F\,du\,dv+G\,dv^2$。度量矩阵 $g$ 也可分解为

$$
A=\left(\begin{matrix}
\sqrt{E}&\frac{F}{\sqrt{E}}\\
0&\sqrt{G-\frac{F^2}{E}}
\end{matrix}\right),g=A^TA
$$

结合第二基本形式，可以求出平均曲率和高斯曲率。
#### 曲面上正交参数的存在性（不是等温坐标系）[^2]

#### 曲面的第二基本形式

设 $n$ 为曲面的单位法向量。第二基本形式为 $\langle d^2r,n\rangle$。由 $\langle dr,n\rangle=0$ 求导，可得 $\langle d^2r,n\rangle=-\langle dr,dn\rangle$。

#### 曲面上曲线的法曲率

设 $s$ 为曲线上按弧长取的参数，$n$ 为曲面的单位法向量。曲线的有符号法曲率为 $\kappa_n=\langle r''(s),n\rangle$。

将第一、第二基本形式代入，得到

$$
\frac{Ldu^2+2Mdudv+Ndv^2}{ds^2}=\frac{Ldu^2+2Mdudv+Ndv^2}{Edu^2+2Fdudv+Gdv^2}
$$

由式子知道法曲率只跟切向量(du,dv)相关，所以我们可以考虑由法截面截取的曲线的法曲率。

#### 主曲率和主方向

每点的法曲率的最大值和最小值称为该点的两个主曲率，两个方向称为该点的主方向。

#### 平均曲率和gauss曲率

记主曲率为 $k_1,k_2$。采用平均值的约定，平均曲率为 $H=(k_1+k_2)/2$，高斯曲率为 $K=k_1 k_2$。gauss曲率在黎曼流形上的推广是截面曲率。

#### 曲面上自然标架场和微分

曲面的自然标架为 $(r_1,r_2,n)$。记第一、第二基本形式的系数为 $g_{\alpha\beta}$ 和 $b_{\alpha\beta}$。逆度量 $g^{\alpha\beta}$ 用于升指标，例如 $b_\alpha{}^\gamma=b_{\alpha t}g^{t\gamma}$。下文对重复出现的一上一下指标求和。

那么自然标架的微分

$$
\frac{\partial r_{\alpha}}{\partial u^{\beta}}= b_{\alpha \beta}n+r_{\gamma}\Gamma^{\gamma}_{\alpha \beta}
$$

单位法向量的导数为

$$
\frac{\partial n}{\partial u^{\beta}}=-b_{\beta}^{\gamma}r_{\gamma}
$$

升起第一个指标可得

$$
\Gamma^{\gamma}_{\alpha \beta}=g^{\gamma i}\Gamma _{i\alpha \beta}
$$

（指标的上升）,

$$
\Gamma _{\gamma \alpha \beta}=\frac{1}{2}\left(\frac{\partial g _{\alpha \gamma}}{\partial u^{\beta}}+\frac{\partial g _{ \gamma \beta}}{\partial u^{\alpha}}-\frac{\partial g _{\alpha \beta}}{\partial u^{\gamma}}\right)
$$

$$
\Gamma^{\gamma}_{\alpha \beta}=g^{\gamma i}\Gamma _{i\alpha \beta}=\frac{1}{2}g^{\gamma i}\left(\frac{\partial g _{\alpha i}}{\partial u^{\beta}}+\frac{\partial g _{i\beta}}{\partial u^{\alpha}}-\frac{\partial g _{\alpha \beta}}{\partial u^{i}}\right)
$$

由上知自然标架的christoffel符号是內蕴的
证明见微分几何初步(陈维桓)P.128

#### 曲面唯一性定理 
（在刚体变换意义下）在$E^3$中，第一基本形式和第二基本形式决定了唯一一个曲面

自然标架场的微分方程组是

$$
d\left(\begin{matrix}
r _{1}\\
r _{2}\\
n
\end{matrix}\right)=\left(\begin{matrix}\left(\Gamma^{\gamma} _{1 \beta}r _{\gamma}+b _{1 \beta}n\right)du^\beta\\
\left(\Gamma^{\gamma} _{2 \beta}r _{\gamma}+b _{2 \beta}n\right)du^\beta\\
\left(-b^{\gamma} _{\beta}r _{\gamma}\right)du^\beta
\end{matrix}\right)
$$

如果这个标架方程有解，其各分量都必须满足

$$
d^2\left(\begin{matrix}
r _{1}\\
r _{2}\\
n
\end{matrix}\right)=0
$$

其中 $d^2=0$ 是外微分的性质。把标架方程代入这一恒等式，即可导出 Gauss–Codazzi 相容条件。

#### Gauss-Codazzi方程

记 $\partial_\beta=\partial/\partial u^\beta$，采用 $R(r_\beta,r_\gamma)r_\alpha=R^\delta{}_{\alpha\beta\gamma}r_\delta$ 及 $R(X,Y)=[\nabla_X,\nabla_Y]-\nabla_{[X,Y]}$ 的符号约定。曲率张量与第二基本形式满足 Gauss 方程：

$$
\begin{aligned}
R^\delta{}_{\alpha\beta\gamma}
 &=\partial_\beta\Gamma^\delta_{\alpha\gamma}
   -\partial_\gamma\Gamma^\delta_{\alpha\beta}
   +\Gamma^\eta_{\alpha\gamma}\Gamma^\delta_{\eta\beta}
   -\Gamma^\eta_{\alpha\beta}\Gamma^\delta_{\eta\gamma}\\
 &=b_{\alpha\gamma} b_\beta{}^\delta-b_{\alpha\beta} b_\gamma{}^\delta.
\end{aligned}
$$

Codazzi 方程为 $\nabla_\gamma b_{\alpha\beta}=\nabla_\beta b_{\alpha\gamma}$。这两组方程是第一、第二基本形式局部实现为欧氏三维空间中曲面的相容条件。

#### gauss theorem
求$\frac{Ldu^2+2Mdudv+Ndv^2}{Edu^2+2Fdudv+Gdv^2}$,的最大值和最小值之积是$\frac{|b|}{|g|}=|b||g^{-1}|$,因为$R _{\delta\alpha\beta\gamma}=g _{\delta\eta}R^{\eta} _{\alpha\beta\gamma}$，可以看出gauss曲率的值是等矩不变量。[^3]

#### 测地曲率，测地挠率

在曲面S上有曲线$u^{\alpha}\left(s\right)$,在曲线上取正交正规坐标架

$e _{i}$,其中$e _{1}=\frac{dr\left(s\right)}{ds}$,$e _{2}=n\times e _{1}$,$e _{3}=n$,

对坐标架微分得到 

$$
d\left(\begin{matrix}
e _{1}\left(s\right)\\
e _{2}\left(s\right)\\
e _{3}\left(s\right)
\end{matrix}\right)=M\left(\begin{matrix}
e _{1}\left(s\right)\\
e _{2}\left(s\right)\\
e _{3}\left(s\right)
\end{matrix}\right)ds
$$

这里 $M$ 是反对称矩阵，其中 $M _{12}$称为测地曲率，$M _{23}$称为测地挠率，$M _{13}$是曲线的法曲率.

$M _{12}=\left(n\times e _1\right)\cdot e'_1=\left(n,e _1,e'_1\right)$,其中三个量都是保长不变量，所以测地曲率是保长不变量。

#### 测地线

曲面上测地曲率等于0的曲线

#### 曲面上向量场的平行移动

#### Gauss-Bonnet公式

在黎曼流形上当度量张量不变时，外微分的积分可以按正常积分计算，但外积符号$\wedge$不可丢。

#### Stokes 公式

#### Poincare Lemma

闭形式但不是恰当形式的例子:

定义在$R^2-0$上的1-form   $\eta=\frac{xdy-ydx}{x^2+y^2}$沿不同闭曲线的积分

定义在$R^3-0$上的2-form   $\eta=\frac{xdy\wedge dz+ydz\wedge dx+zdx\wedge dy}{\left(x^2+y^2+z^2\right)^{\frac{3}{2}}}$

### 现代微分几何

#### Definition（流形的凸性）

可定向流形流形的方向是单射。（准确的说可定向流形有一个类似gauss映射的推广函数，它是单射）

#### 梯度算子

给定黎曼度量 $g$，梯度算子将光滑函数 $f$ 映为向量场 $\operatorname{grad}f$。

它由 $g(\operatorname{grad} f,X)=df(X)=X(f)$ 唯一确定。

在梯度非零的点，将梯度归一化便得到方向导数最大的单位切向量。

#### Ricci flow

给一个黎曼流形M,配有黎曼度量$g _{0}$.

假设度量矩阵g是关于t的函数，且这个函数由常微分方程组$\frac{dg _{ij}}{dt}=-2 R _{ij}$，初始条件$g\left(0\right)=g _0$确定。$R _{ij}$是Ricci tensor.那么$g\left(t\right)$是Ricci flow

#### 黎曼流形上的散度算子

[这里](https://zhuanlan.zhihu.com/p/105097175?utm_source=qq)

[这里](https://blog.csdn.net/weixin_30415801/article/details/96829679)

laplace算子在流形上的推广为拉普拉斯-贝尔特拉米算子,在微分形式上的推广是拉普拉斯–德拉姆算子。

[拉普拉斯–贝尔特拉米算子](https://baike.baidu.com/item/拉普拉斯-贝尔特拉米算子/19136598)

#### Stokes公式

在Rudin的一书中有Stokes公式的[证明](https://zhuanlan.zhihu.com/p/23870023)

#### Poincare引理

[^1]: 概括而言正则流形是每点切空间和流形维数相同
[^2]: 维数大于等于3的黎曼流形不一定存在正交参数系。正交坐标系要求第一基本形式F=0，等温坐标系要求F=0,E=G(保角).

[^3]: 內蕴几何是研究等矩变换不变量的几何，但是等矩变换不是保持度量g一直不变
