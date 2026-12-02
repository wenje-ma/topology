# week11

> **定义 4.4 (Cauchy 列)**
> 
> 度量空间中的序列 $\{x_i\}$ 称为 Cauchy 列, 若 $\lim_{i,j\to\infty}d(x_i,x_j)=0$. (讲义第 4 讲, p6)

> **定义 4.5 (完备度量空间)**
> 
> 每个 Cauchy 列都收敛 (极限属于该空间) 的度量空间称为完备的. (讲义第 4 讲, p6)

## 11.1 (绝对收敛级数与完备性)

考虑一个赋范线性空间 $E$. 称 $E$ 中的级数 $\sum_{n\ge0}u_n$ 绝对收敛, 如果实级数 $\sum_{n\ge0}\lvert{}u_n\rvert$ 收敛.

(1) 证明如果 $E$ 是完备的, 那么所有绝对收敛的级数 $\sum_{n\ge0}u_n$ 都是收敛的;

(2) 现在不假设 $E$ 是完备的, 但假设 $E$ 中所有绝对收敛级数都是收敛的. 设 $S_n$ 是 $E$ 中的 Cauchy 列. 证明可以用归纳法找出 $\phi(1)<\phi(2)<\cdots$ 使得 $\forall{}n\ge\phi(k)$, $\lvert{}S_n-S_{\phi(k)}\rvert<2^{-k}$;

(3) 定义 $u_k=S_{\phi(k+1)}-S_{\phi(k)}$, 证明在第 (2) 小题的条件下 $E$ 是完备的.

2024 年卷 A 题二.

### 解答 11.1

(1) 记部分和 $S_n=\sum_{k=0}^{n}u_k$. 由于已知 $\sum_k\lvert{}u_k\rvert$ 收敛, 则对任意 $\varepsilon>0$ 存在 $N$ 使 $m>n\ge{}N$ 时 $\sum_{k=n+1}^{m}\lvert{}u_k\rvert<\varepsilon$. 由三角不等式, $\lvert{}S_m-S_n\rvert=\lvert\sum_{k=n+1}^{m}u_k\rvert\le\sum_{k=n+1}^{m}\lvert{}u_k\rvert<\varepsilon$, 故 $\{S_n\}$ 是**定义 4.4 (Cauchy 列)**, 由 $E$ 是 (**定义 4.5 (完备度量空间)**) 它收敛, 即级数收敛. $\blacksquare$

(2) 由于 $\{S_n\}$ 是**定义 4.4 (Cauchy 列)**, 则存在一个 $N_k$ 为使得 $n,m\ge{}N_k$ 时 $\lvert{}S_n-S_m\rvert<2^{-k}$ 的整数. 令 $\phi(1)=N_1$, 并归纳地令 $\phi(k+1)=\max\{\phi(k)+1,N_{k+1}\}$, 则 $\phi$ 严格递增且 $\phi(k)\ge{}N_k$ 对一切 $k$ 成立. 于是对 $n\ge\phi(k)$, 下标 $n$ 与 $\phi(k)$ 都不小于 $N_k$, 故 $\lvert{}S_n-S_{\phi(k)}\rvert<2^{-k}$. $\blacksquare$

(3) 由第 (2) 小题 $\lvert{}u_k\rvert=\lvert{}S_{\phi(k+1)}-S_{\phi(k)}\rvert<2^{-k}$, 故 $\sum_k\lvert{}u_k\rvert\le\sum_k2^{-k}<+\infty$, 即 $\sum_ku_k$ 绝对收敛, 则 $\sum_ku_k$ 收敛, 其部分和 $\sum_{k=1}^{m}u_k=S_{\phi(m+1)}-S_{\phi(1)}$ 收敛到 $0$, 故子列 $S_{\phi(m)}$ 收敛到某 $S\in{}E$. $\blacksquare$ 而子列本就是原 Cauchy 列中的元素, 子列收敛故原 Cauchy 也收敛至 $S$. 由**定义 4.5 (完备度量空间)**, Cahychy 任意, 则 $E$ 完备. $\blacksquare$
