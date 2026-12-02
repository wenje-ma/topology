# week10

> **定义 1.6 (拓扑基)**
> 
> 一族子集 $\mathcal{B}$ 称为 $X$ 上某拓扑的基, 若 $X=\bigcup_{B\in\mathcal{B}}B$, 且对任意 $x\in{}X$ 与 $B_1,B_2\in\mathcal{B}$ 满足 $x\in{}B_1\cap{}B_2$, 存在 $B_3\in\mathcal{B}$ 使 $x\in{}B_3\subset{}B_1\cap{}B_2$; 该拓扑的开集恰为 $\mathcal{B}$ 中元素之并. (讲义第 1 讲, p12)

> **定理 1.7 (基判据)**
> 
> $\mathcal{B}$ 是拓扑 $\mathcal{O}$ 的基当且仅当 $\mathcal{B}\subset\mathcal{O}$, 且对任意 $O\in\mathcal{O}$ 与 $x\in{}O$ 存在 $B\in\mathcal{B}$ 使 $x\in{}B\subset{}O$. (讲义第 1 讲, p13)

> **定义 1.12 (稠密与可分)**
> 
> 称 $A\subset{}X$ 稠密, 若 $\overline{A}=X$; 有可数稠密子集的空间称为可分的. (讲义第 1 讲, p17)

> **定义 1.13 (极限点与孤立点)**
> 
> 称 $x$ 是 $A$ 的极限点, 若 $x$ 的每个邻域都含 $A-\left\{x\right\}$ 的点; 不是极限点的 $A$ 中点是孤立的. (讲义第 1 讲, p18)

> **定义 3.1 (开覆盖与紧致)**
> 
> $X$ 的开覆盖是一族开集 $\left\{U_i\right\}$ 使 $\bigcup_iU_i=X$; 若从中能取出有限个仍覆盖 $X$, 称它有有限子覆盖. 每个开覆盖都有有限子覆盖的空间称为紧致空间. (讲义第 3 讲, p2)

> **定理 4.2 (序列紧度量空间有可数基)**
> 
> 序列紧的度量空间有可数基. (讲义第 4 讲, p3)

## 10.1 (每个无穷子集都有极限点的度量空间紧致)

考虑一个度量空间 $X$, 使得其中任意无穷子集都有一个极限点.

(1) 证明对任意 $\delta>0$, $X$ 能被有限个半径为 $\delta$ 的小球覆盖;

(2) 证明 $X$ 是可分度量空间;

(3) 证明 $X$ 有一个可数的基;

(4) 证明 $X$ 是紧致空间;

(5) 附加题. 证明紧致度量空间 $K$ 一定可分.

2024 年卷 C 题二.

### 解答 10.1

(1) 设 $\delta>0$. 取点 $x_i$ 满足 $d\left(x_i,x_{i-1}\right)>\delta$. 该过程必在有限步停止, 否则无法保证任意无穷子集都有一个极限点. 设过程停在 $x_1,\dots,x_N$. 由停止条件, 对每个 $x\in{}X$ 存在 $i\le{}N$ 使 $d\left(x,x_i\right)<\delta$, 否则 $x$ 会被选入, 与停止条件矛盾. 故 $X$ 被 $B\left(x_i,\delta\right)$ 覆盖. $\blacksquare$

(2) 对每个 $n\ge1$, 由 (1) 知, 存在有限集 $C_n$ 使 $X=\bigcup_{c\in{}C_n}B\left(c,\frac{1}{n}\right)$. 令 $C=\bigcup_nC_n$, 它是可数集. 对任意 $x\in{}X$ 与 $n$, 存在 $c\in{}C_n\subset{}C$ 使 $d\left(x,c\right)<\frac{1}{n}$, 故 $x$ 属于 $\overline{C}$. 由**定义 1.12 (稠密与可分)** $C$ 可数稠密, $X$ 可分. $\blacksquare$

(3) 令 $\mathcal{B}=\left\{B\left(c,q\right):c\in{}C,q\in\mathbb{Q}_{>0}\right\}$, 它是可数集. $\blacksquare$ 验证**定义 1.6 (拓扑基)** 的条件: 每个 $B\left(c,q\right)$ 是开集; $\bigcup\mathcal{B}=X$. 加细: 设 $x\in{}B\left(c_1,q_1\right)\cap{}B\left(c_2,q_2\right)$, 由于 $C$ 可数稠密且有理数稠密, 故存在一个 $B\left(c,q\right)$ 满足 $x\in{}B\left(c,q\right)\subset{}B\left(c_1,q_1\right)\cap{}B\left(c_2,q_2\right)$. 故 $\mathcal{B}$ 是 $X$ 的可数基. $\blacksquare$

(4) 设 $\left\{U_i\right\}$ 是 $X$ 的开覆盖, $\mathcal{B}$ 是 (3) 的可数基. 由于 $\bigcup_{i\in{}I}U_i\supset{}X=\bigcup\mathcal{B}$, 则每个开覆盖都有可数子覆盖. $\blacksquare$ 反设可数子覆盖没有有限子覆盖. 则对每个 $m$ 存在 $x_m\in{}X-\bigcup_{j\le{}m}U_{i\left(j\right)}$. 故 $\left\{x_m\right\}$ 无穷, 否则与其没有有限子覆盖矛盾. 由假设有极限点 $x$, 其必落在某 $B_k$, 由 (1) 知 $B_k$ 中必含 $\left\{x_m\right\}$ 中无穷多个点. 取 $B_k\in\mathcal{B}$ 即被有限子覆盖盖住了, 与假设矛盾. 故有可数覆盖必有有限子覆盖, 由**定义 3.1 (开覆盖与紧致)** $X$ 紧致. $\blacksquare$

(5) 由第 (4) 小题 $K$ 紧, 故由**定理 4.2 (序列紧度量空间有可数基)** $K$ 有可数基 $\left\{V_\alpha\right\}$, 在每个非空 $V_\alpha$ 中取一点得可数集 $D$, 则 $\overline{D}=K$, 由**定义 1.12 (稠密与可分)** $K$ 可分. $\blacksquare$
