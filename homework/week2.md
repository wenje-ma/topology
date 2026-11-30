# week2

> **命题 1.1 ($\mathbb{R}$ 中的连通集与紧集)**
> 
> $\mathbb{R}$ 的子集连通当且仅当它是区间; 紧当且仅当它闭且有界. (讲义第 1 讲, p6)

> **命题 1.9 (连续的复合与基上的判定)**
> 
> 连续映射的复合连续; 验证 $f:X\to{}Y$ 连续只需对 $Y$ 的基元素 $U$ 验证 $f^{-1}\left(U\right)$ 开. (讲义第 1 讲, p14)

> **定义 1.11 (闭包, 内部与边界)**
> 
> $A\subset{}X$ 的闭包 $\overline{A}$ 是包含 $A$ 的最小闭集; 内部是含于 $A$ 的最大开集; 边界是 $\overline{A}$ 与内部的差. (讲义第 1 讲, p17)

> **命题 1.14 (连续函数构成代数)**
> 
> 设 $C\left(X\right)$ 是 $X$ 上连续实值函数之集, 则它对加法与乘法封闭, 含常值 $1$, 且绝对值仍连续. (讲义第 1 讲, p22)

> **定义 1.15 (邻域与序列收敛)**
> 
> $x$ 的邻域是含 $x$ 的开集. 称 $x_n\to{}x$, 若对 $x$ 的每个邻域 $V$ 存在 $N$ 使 $n\ge{}N$ 时 $x_n\in{}V$. (讲义第 1 讲, p23)

> **定义 2.1 (连通空间)**
> 
> 称 $X$ 连通, 若它不能写成两个不交非空开集之并; 子集 $A\subset{}X$ 连通指它在子空间拓扑下连通. (讲义第 2 讲, p11)

> **定理 2.2 (连续像连通)**
> 
> 若 $f:X\to{}Y$ 连续且 $X$ 连通, 则 $f\left(X\right)$ 连通. (讲义第 2 讲, p14)

> **定义 2.3 (凸集)**
> 
> 称 $K\subset\mathbb{R}^n$ 凸, 若 $K$ 中任意两点之间的连线段含于 $K$; 凸集对凸组合封闭, 即 $\sum_i\lambda_ix_i\in{}K$ 只要 $x_i\in{}K$, $\lambda_i\ge0$, $\sum_i\lambda_i=1$. (讲义第 2 讲, p16)

> **命题 2.4 (凸集路径连通)**
> 
> $\mathbb{R}^n$ 中的凸集路径连通, 从而连通. (讲义第 2 讲, p16)

> **定理 2.5 (路径连通蕴含连通)**
> 
> 路径连通空间连通. (讲义第 2 讲, p16)

> **定理 2.6 (夹逼与闭包保持连通)**
> 
> 若 $E$ 连通且 $E\subset{}D\subset\overline{E}$, 则 $D$ 连通; 特别地连通集的闭包连通. (讲义第 2 讲, p20)

## 2.1 (差商的像与导函数的值域)

考虑一个可微的函数 $f:\mathbb{R}\to\mathbb{R}$, 不假设 $f'$ 连续. 考虑 $\mathbb{R}$ 上的非平凡开区间 $I$.

(1) 考虑集合 $A=\left\{\left(x,y\right)\in{}I^2:x<{}y\right\}$. 证明 $A$ 在最自然的拓扑下是连通集;

(2) 考虑在 $A$ 上定义的实函数 $F\left(x,y\right)=\frac{f\left(x\right)-f\left(y\right)}{x-y}$. 证明 $\Gamma=F\left(A\right)$ 是 $\mathbb{R}$ 中的连通集;

(3) 证明 $\Gamma\subset{}f'\left(I\right)\subset\overline{\Gamma}$;

(4) 证明 $f'\left(I\right)$ 是 $\mathbb{R}$ 中的区间.

2024 年卷 A 题一.

### 解答 2.1

(1) $I\times{}I$ 上最自然的拓扑即乘积拓扑. 由**定义 2.3 (凸集)**, 设 $\left(x_1,y_1\right),\left(x_2,y_2\right)\in{}A$, $t\in\left[0,1\right]$. 则 $\left(1-t\right)x_1+tx_2<\left(1-t\right)y_1+ty_2$, 故 $\left(\left(1-t\right)x_1+tx_2,\left(1-t\right)y_1+ty_2\right)\in{}A$, $A$ 凸; 由**命题 2.4 (凸集路径连通)** $A$ 路径连通; 由**定理 2.5 (路径连通蕴含连通)** $A$ 连通. $\blacksquare$

(2) $f$ 可微故 $F\left(x,y\right)=\frac{f\left(x\right)-f\left(y\right)}{x-y}$ 连续. 由 (2) 知 $A$ 连通, 由**定理 2.2 (连续像连通)** $\Gamma=F\left(A\right)$ 连通. $\blacksquare$

(3) ($\Gamma\subset{}f'\left(I\right)$) 由微分中值定理, 存在 $c\in\left(x,y\right)\in{}A\subset{}I$ 使 $F\left(x,y\right)=\frac{f\left(x\right)-f\left(y\right)}{x-y}=f'\left(c\right)$, 故 $\Gamma\subset{}f'\left(I\right)$. $\blacksquare$ ($f'\left(I\right)\subset\overline{\Gamma}$) 设 $x\in{}I$. 由导数定义, 存在 $y_n\in{}I\setminus\left\{x\right\}$ 使 $y_n\to{}x$ 使得 $f'\left(x\right)=\lim_{n\to\infty}\frac{f\left(x\right)-f\left(y_n\right)}{x-y_n}=\lim_{n\to\infty}F\left(x,y_n\right)\in\overline{\Gamma}$. $\blacksquare$

(4) 由 (3), $\Gamma$ 与 $\overline{\Gamma}$ 均是区间, 则 $f'\left(I\right)$ 也是区间. $\blacksquare$