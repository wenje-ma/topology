# week9

> **命题 1.1 ($\mathbb{R}$ 中的连通集与紧集)**
> 
> $\mathbb{R}$ 的子集连通当且仅当它是区间; 紧当且仅当它闭且有界. (讲义第 1 讲, p6)

> **定义 1.8 (连续映射)**
> 
> 称 $f:X\to{}Y$ 连续, 若对任意开集 $U\subset{}Y$, 原像 $f^{-1}\left(U\right)$ 是 $X$ 中的开集. (讲义第 1 讲, p14)

> **定义 1.10 (同胚)**
> 
> 连续双射 $f:X\to{}Y$ 若其逆也连续, 称为同胚; $x\mapsto{}px$ ($p>0$) 是 $\mathbb{R}$ 的自同胚. (讲义第 1 讲, p15)

> **定义 1.11 (闭包, 内部与边界)**
> 
> $A\subset{}X$ 的闭包 $\overline{A}$ 是包含 $A$ 的最小闭集; 内部是含于 $A$ 的最大开集; 边界是 $\overline{A}$ 与内部的差. (讲义第 1 讲, p17)

> **定义 1.12 (稠密与可分)**
> 
> 称 $A\subset{}X$ 稠密, 若 $\overline{A}=X$; 有可数稠密子集的空间称为可分的. (讲义第 1 讲, p17)

> **命题 1.14 (连续函数构成代数)**
> 
> 设 $C\left(X\right)$ 是 $X$ 上连续实值函数之集, 则它对加法与乘法封闭, 含常值 $1$, 且绝对值仍连续. (讲义第 1 讲, p22)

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

> **定理 2.7 (连通族之并)**
> 
> 若连通集族中任意两个都可由族中有限个成员连成链 (例如有公共点), 则其并连通. (讲义第 2 讲, p24)

> **命题 4.1 (度量空间的序列刻画)**
> 
> 在度量空间中, $x$ 是 $A$ 的极限点当且仅当有 $\left\{x_n\right\}\subset{}A-\left\{x\right\}$ 使 $x_n\to{}x$; $A$ 闭当且仅当其中收敛序列的极限仍在 $A$ 中. (讲义第 4 讲, p2)

> **定义 4.4 (Cauchy 列)**
> 
> 度量空间中的序列 $\left\{x_i\right\}$ 称为 Cauchy 列, 若 $\lim_{i,j\to\infty}d\left(x_i,x_j\right)=0$. (讲义第 4 讲, p6)

> **定义 4.5 (完备度量空间)**
> 
> 每个 Cauchy 列都收敛 (极限属于该空间) 的度量空间称为完备的. (讲义第 4 讲, p6)

> **定理 4.6 (完备空间的闭子集完备)**
> 
> 完备度量空间的闭子集在诱导度量下完备. (讲义第 4 讲, p7)

> **命题 4.8 ($\mathbb{R}^n$ 完备)**
> 
> $\mathbb{R}^n$ 在通常度量下完备. (讲义第 4 讲, p9)

> **定理 4.10 (Baire 纲定理)**
> 
> 若 $X$ 是完备度量空间, $\left\{U_i\right\}_{i\ge1}$ 是一列稠密开集, 则 $\bigcap_iU_i$ 稠密. 等价地, 若 $X$ 完备且 $X$ 是一列递增闭集之并, 则其中某个闭集有内点.  (讲义第 4 讲, p31)

## 9.1 (Baire 纲版本, 球面与双曲面的连通性, 开子空间的完备化)

本大题各小题相互独立.

(1) 写出 Baire 纲定理的一个版本;

(2) 证明空间 $S^2=\left\{\left(x,y,z\right)\in\mathbb{R}^3:x^2+y^2+z^2=1\right\}$ 是连通的; 证明空间 $H^2=\left\{\left(x,y,z\right)\in\mathbb{R}^3:x^2+y^2-z^2=-1\right\}$ 不是连通的;

(3) 设 $\left(X,d\right)$ 是完备度量空间. 证明若 $F\subset{}X$ 是闭子空间, 则 $\left(F,d\right)$ 完备; 证明若 $O\subset{}X$ 是开子空间, 则 $\left(O,d\right)$ 不一定完备;

(4) 附加题. 设 $\left(X,d\right)$ 完备, $O\subset{}X$ 开. 证明存在 $O$ 上由 $d$ 诱导的度量 $d'$ 使 $\left(O,d'\right)$ 完备.

2024 年卷 C 题一.

### 解答 9.1

(1) 由**定理 4.10 (Baire 纲定理)**: 若 $X$ 是完备度量空间, $\left\{U_i\right\}_{i\ge1}$ 是一列稠密开集, 则 $\bigcap_iU_i$ 稠密. 等价地, 若 $X$ 完备且 $X$ 是一列递增闭集之并, 则其中某个闭集有内点. $\blacksquare$

(2) 记 $D=\left\{\left(x,y\right):x^2+y^2\le1\right\}$, 它是 $\mathbb{R}^2$ 中的凸集 (**定义 2.3 (凸集)**), 由**命题 2.4 (凸集路径连通)** 连通. 映射 $\left(x,y\right)\mapsto\left(x,y,\pm\sqrt{1-x^2-y^2}\right)$ 在 $D$ 上连续 (根号在 $\left[0,1\right]$ 上连续), 由**定理 2.2 (连续像连通)** 它们的像 $D_+,D_-$ 连通, 且 $D_+\cup{}D_-=S^2$. 两者都含赤道圆 $\left\{\left(x,y,0\right):x^2+y^2=1\right\}\neq\emptyset$, 由**定理 2.7 (连通族之并)** $S^2=D_+\cup{}D_-$ 连通. $\blacksquare$ 对 $H^2$: 由 $x^2+y^2-z^2=-1$ 得 $z^2=1+x^2+y^2\ge1$, 故 $H^2\subset\left\{z\ge1\right\}\cup\left\{z\le-1\right\}$. 由**定义 2.1 (连通空间)**, $H^2$ 不连通. $\blacksquare$

(3) 由**定理 4.6 (完备空间的闭子集完备)**, 闭情形易证. $\blacksquare$ 对于开情形, 取 $X=\mathbb{R}$, $O=\left(0,1\right)$. 序列 $x_n=\frac{1}{n}$ 在 $\left(0,1\right)$ 中 Cauchy (**定义 4.4 (Cauchy 列)**); 若它在 $\left(0,1\right)$ 的子空间度量下收敛到 $x$, 则它作为 $\mathbb{R}$ 中的序列也收敛到 $x$, 而 $\frac{1}{n}\to0$ 于 $\mathbb{R}$ 且极限唯一, 但 $x=0\notin{}O$ 矛盾. 由**定义 4.5 (完备度量空间)** $\left(O,d\right)$ 不完备. $\blacksquare$

(4) 只需构造一个 $d'$, 保证其在边界时爆炸, 从而筛出原本极限在边界的 Cauchy 列. 令 $g\left(x\right)=d\left(x,X-O\right)=\inf\left\{d\left(x,y\right):y\in{}X-O\right\}$, $\phi\left(x\right)=\frac{1}{g\left(x\right)}$, 及 $d'\left(x,y\right)=d\left(x,y\right)+\left|\phi\left(x\right)-\phi\left(y\right)\right|$. 易证 $d'$ 是 $O$ 上的度量, 且 $d\le{}d'$. $\blacksquare$ 当一列 Cauchy 列 $\left\{x_n\right\}\to{}x\in{}O$ 时与 $d$ 情形相同; 当一列 Cauchy 列 $\left\{x_n\right\}\to{}x\in\partial{}O$ 时, 此时 $\phi\left(x_n\right)=\frac{1}{g\left(x_n\right)}\to+\infty$, 说明此时的 $\left\{x_n\right\}$ 不再是 Cauchy 列. 因此 $\left(O,d'\right)$ 完备. $\blacksquare$
