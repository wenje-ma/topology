# week5

> **定义 1.8 (连续映射)**
> 
> 称 $f:X\to{}Y$ 连续, 若对任意开集 $U\subset{}Y$, 原像 $f^{-1}\left(U\right)$ 是 $X$ 中的开集. (讲义第 1 讲, p14)

> **命题 1.9 (连续的复合与基上的判定)**
> 
> 连续映射的复合连续; 验证 $f:X\to{}Y$ 连续只需对 $Y$ 的基元素 $U$ 验证 $f^{-1}\left(U\right)$ 开. (讲义第 1 讲, p14)

> **命题 1.14 (连续函数构成代数)**
> 
> 设 $C\left(X\right)$ 是 $X$ 上连续实值函数之集, 则它对加法与乘法封闭, 含常值 $1$, 且绝对值仍连续. (讲义第 1 讲, p22)

> **定义 2.3 (凸集)**
> 
> 称 $K\subset\mathbb{R}^n$ 凸, 若 $K$ 中任意两点之间的连线段含于 $K$; 凸集对凸组合封闭, 即 $\sum_i\lambda_ix_i\in{}K$ 只要 $x_i\in{}K$, $\lambda_i\ge0$, $\sum_i\lambda_i=1$. (讲义第 2 讲, p16)

> **定理 3.2 (连续像紧)**
> 
> 紧空间的连续像是紧的: 若 $f:X\to{}Y$ 连续且 $X$ 紧, 则 $f\left(X\right)$ 紧. (讲义第 3 讲, p5)

> **定理 3.3 (紧空间的闭子集紧)**
> 
> 若 $X$ 紧, 则 $X$ 的每个闭子集紧. (讲义第 3 讲, p6)

> **定理 3.4 (Hausdorff 空间中紧集闭)**
> 
> 若 $X$ 是 Hausdorff 空间, 则 $X$ 的每个紧子集闭. (讲义第 3 讲, p7)

> **定理 3.5 (有限交性质)**
> 
> 设 $X$ 紧, $\mathcal{F}$ 是 $X$ 的一族闭子集, 且其中任意有限个交非空, 则 $\bigcap_{F\in\mathcal{F}}F$ 非空. (讲义第 3 讲, p9)

> **命题 3.6 ($\mathbb{R}^n$ 中的紧集)**
> 
> $\mathbb{R}^n$ 的子集紧当且仅当它闭且有界. (讲义第 3 讲, p10)

> **定理 3.7 (紧集上的极值)**
> 
> 紧集上的连续实值函数取到最大值与最小值. (讲义第 3 讲, p11)

## 5.1 (紧凸集上连续仿射映射的不动点: 角谷-Markov 定理)

设 $E$ 为一个有限维的 $\mathbb{R}$ 线性空间, $K$ 为 $E$ 的一个非空紧凸集. 设 $u:E\to{}E$ 是线性映射, 且 $u\left(K\right)\subset{}K$. 对任意 $n\ge1$, 定义 $u_n=\frac{1}{n}\left(\operatorname{Id}_E+u+u^2+\cdots+u^{n-1}\right)$, 其中 $\operatorname{Id}_E$ 是 $E$ 上的恒同映射.

(0) 证明 $u$ 是连续的;

(1) 证明对任意 $n\ge1$, $u_n\left(K\right)$ 是 $K$ 中的紧致凸集合;

(2) 证明 $u_4\left(K\right)\subset{}u_2\left(K\right)$;

(3) 证明对任意 $n\ge1$, $u_{n!}\left(K\right)\subset{}u_{\left(n-1\right)!}\left(K\right)$, 其中 $n!$ 是 $n$ 的阶乘;

(4) 证明 $\bigcap_{n\ge1}u_{n!}\left(K\right)$ 是非空紧致凸集, 且 $\bigcap_{n\ge1}u_{n!}\left(K\right)=\bigcap_{n\ge1}u_n\left(K\right)$;

(5) 证明 $\bigcap_{n\ge1}u_n\left(K\right)$ 就是 $u$ 的所有不动点的集合.

2025 年卷 A 题二.

### 解答 5.1

(0) 在有限维的 $\mathbb{R}$ 线性空间 $E$ 中, 设 $x,y\in{}E$, 则线性映射 $u$ 满足 $\left\|u\left(x\right)-u\left(y\right)\right\|=\left\|u\left(x-y\right)\right\|\le\left\|u\right\|\left\|x-y\right\|$, 这正是利普西茨连续, 故连续. $\blacksquare$

(1) 由 (0) 与连续函数的复合连续, $u_n$ 连续; $K$ 紧, 由**定理 3.2 (连续像紧)** $u_n\left(K\right)$ 紧. $\blacksquare$ $u_n\left(x\right)$ 是 $K$ 中 $n$ 个点的凸组合, 由**定义 2.3 (凸集)** $u_n\left(x\right)\in{}K$, 则 $u_n\left(K\right)$ 是凸集合. $\blacksquare$

(2) 依据 $u_n$ 的定义, $u_4\left(x\right)=\frac{1}{4}\left(x+u\left(x\right)+u^2\left(x\right)+u^3\left(x\right)\right)=\frac{1}{2}\left(u_2\left(x\right)+u_2\left(u^2\left(x\right)\right)\right)$. 由 (1) $u_2\left(K\right)$, $u_4\left(K\right)$ 凸, 于是 $u_4\left(x\right)\in{}u_2\left(K\right)$. 故 $u_4\left(K\right)\subset{}u_2\left(K\right)$. $\blacksquare$

(3) 一般地证明 $u_{mn}\left(K\right)\subset{}u_n\left(K\right)$ 对 $m,n\ge1$ 成立. 对 $x\in{}E$, $u_{mn}\left(x\right)=\frac1{mn}\sum_{k=0}^{mn-1}u^k\left(x\right)=\frac1{mn}\sum_{j=0}^{m-1}\sum_{t=0}^{n-1}u^{jn+t}\left(x\right)=\frac1m\sum_{j=0}^{m-1}\left(\frac1n\sum_{t=0}^{n-1}u^t\left(u^{jn}\left(x\right)\right)\right)=\frac1m\sum_{j=0}^{m-1}u_n\left(u^{jn}\left(x\right)\right)$. 若 $x\in{}K$, 则 $u^{jn}\left(x\right)\in{}K$; 由 (1) 知 $u_n\left(K\right)$ 凸. 取 $m=n!$ 即证毕. $\blacksquare$

(4) 记 $G_n=u_{n!}\left(K\right)$. 由 (3) 知 $\left\{G_n\right\}$ 递减, 每个 $G_n$ 由 (1) 知其紧且非空, 凸. 赋范空间是 Hausdorff 空间, 故由**定理 3.4 (Hausdorff 空间中紧集闭)** 每个 $G_n$ 闭. 递减闭集族具有有限交性质, 由**定理 3.5 (有限交性质)** $\bigcap_nG_n$ 非空. 而紧与凸易证其继承. $\blacksquare$ 由 (3) 知 $\bigcap_{n}u_{n!}\left(K\right)\subset\bigcap_nu_n\left(K\right)$; 反向包含由 $\left\{n!\right\}\subset\mathbb{N}$ 故显易证. $\blacksquare$

(5) 设 $x\in\bigcap_nu_n\left(K\right)$. 由 $u_1=\operatorname{Id}_E$ 与第 (4) 小题的等式, $x\in{}K$. 对每个 $n$ 存在 $y_n\in{}K$ 使 $x=u_n\left(y_n\right)=\frac{1}{n}\sum_{k=0}^{n-1}u^k\left(y_n\right)$, 于是 $x-u\left(x\right)=\frac{1}{n}\left(y_n-u^n\left(y_n\right)\right)$. 两端取范数, 由 $y_n,u^n\left(y_n\right)\in{}K$ 与**定理 3.7 (紧集上的极值)** (函数 $\left|\cdot\right|$ 在 $K$ 上有上界 $M$) 得 $\left|x-u\left(x\right)\right|\le\frac{2M}{n}\to0$. $\blacksquare$
