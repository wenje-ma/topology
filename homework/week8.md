# week8

> **定义 1.6 (拓扑基)**
> 
> 一族子集 $\mathcal{B}$ 称为 $X$ 上某拓扑的基, 若 $X=\bigcup_{B\in\mathcal{B}}B$, 且对任意 $x\in{}X$ 与 $B_1,B_2\in\mathcal{B}$ 满足 $x\in{}B_1\cap{}B_2$, 存在 $B_3\in\mathcal{B}$ 使 $x\in{}B_3\subset{}B_1\cap{}B_2$; 该拓扑的开集恰为 $\mathcal{B}$ 中元素之并. (讲义第 1 讲, p12)

> **定理 1.7 (基判据)**
> 
> $\mathcal{B}$ 是拓扑 $\mathcal{O}$ 的基当且仅当 $\mathcal{B}\subset\mathcal{O}$, 且对任意 $O\in\mathcal{O}$ 与 $x\in{}O$ 存在 $B\in\mathcal{B}$ 使 $x\in{}B\subset{}O$. (讲义第 1 讲, p13)

> **定义 1.8 (连续映射)**
> 
> 称 $f:X\to{}Y$ 连续, 若对任意开集 $U\subset{}Y$, 原像 $f^{-1}(U)$ 是 $X$ 中的开集. (讲义第 1 讲, p14)

> **定义 1.10 (同胚)**
> 
> 连续双射 $f:X\to{}Y$ 若其逆也连续, 称为同胚; $x\mapsto{}px$ ($p>0$) 是 $\mathbb{R}$ 的自同胚. (讲义第 1 讲, p15)

> **定义 4.4 (Cauchy 列)**
> 
> 度量空间中的序列 $\{x_i\}$ 称为 Cauchy 列, 若 $\lim_{i,j\to\infty}d(x_i,x_j)=0$. (讲义第 4 讲, p6)

> **定义 4.5 (完备度量空间)**
> 
> 每个 Cauchy 列都收敛 (极限属于该空间) 的度量空间称为完备的. (讲义第 4 讲, p6)

> **定理 4.6 (完备空间的闭子集完备)**
> 
> 完备度量空间的闭子集在诱导度量下完备. (讲义第 4 讲, p7)

> **命题 4.8 ($\mathbb{R}^n$ 完备)**
> 
> $\mathbb{R}^n$ 在通常度量下完备. (讲义第 4 讲, p9)

## 8.1 (倒数度量)

考虑在 $x,y\in(0,\infty)$ 上定义的函数 $\delta(x,y)=\lvert\frac{1}{x}-\frac{1}{y}\rvert$.

(1) 证明 $\delta$ 是一个在 $(0,\infty)$ 上的度量;

(2) 证明由 $\delta$ 在 $(0,\infty)$ 上诱导的拓扑就是最常见的 (欧式) 拓扑;

(3) 证明度量空间 $((0,\infty),\delta)$ 不是完备的;

(4) 证明度量空间 $(\left(0,1\right],\delta)$ 是完备的.

2024 年卷 B 题二.

### 解答 8.1

(1) 正定性: $\delta(x,y)\ge0$, 且 $\delta(x,y)=0$ 当且仅当 $\frac{1}{x}=\frac{1}{y}$ 当且仅当 $x=y$. $\blacksquare$ 对称性显然. $\blacksquare$ 三角不等式: $\delta(x,z)=\lvert\frac{1}{x}-\frac{1}{z}\rvert\le\lvert\frac{1}{x}-\frac{1}{y}\rvert+\lvert\frac{1}{y}-\frac{1}{z}\rvert=\delta(x,y)+\delta(y,z)$. $\blacksquare$

(2) 令 $\varphi(x)=\frac{1}{x}$, $B_\delta(x,r)=\{y:\delta(x,y)<{}r\}$ 与 $B(u,r)=\{v:\lvert{}v-u\rvert<{}r\}$. 则 $\delta$-开集 $B_\delta(x,r)=\varphi^{-1}(B(\varphi(x),r))$, 由**定义 1.8 (连续映射)**, $\varphi$ 连续, 故它是通常拓扑下的开集; $\blacksquare$ 反之, 通常拓扑下的开集 $B(\varphi(x),r)=\varphi(B_\delta(x,r))$, 且 $\varphi$ 是双射, 故它是 $\delta$-开集. $\blacksquare$

(3) 取 $x_n=n$. 对 $m,n$ 有 $\delta(x_n,x_m)=\lvert\frac{1}{n}-\frac{1}{m}\rvert\to0$ ($m,n\to\infty$), 故 $\{x_n\}$ 是**定义 4.4 (Cauchy 列)**. 若它在 $(0,\infty)$ 中 $\delta$-收敛到 $x$, 则 $\frac{1}{n}=\varphi(x_n)\to\varphi(x)=\frac{1}{x}=0$ 矛盾. 由**定义 4.5 (完备度量空间)** 知 $((0,\infty),\delta)$ 不完备. $\blacksquare$

(4) $\varphi$ 把 $\left(0,1\right]$ 双射到 $\left[1,\infty\right)$. 已知 $\left[1,\infty\right)$ 在 $\mathbb{R}$ 中闭, 由**命题 4.8 ($\mathbb{R}^n$ 完备)** 与**定理 4.6 (完备空间的闭子集完备)** 它完备. 由 $\varphi^{-1}$ 连续知 $(\left(0,1\right],\delta)$ 完备. $\blacksquare$
