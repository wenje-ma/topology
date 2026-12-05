# week6

## 6.1 (de Bruijn-Erdős 定理)

考虑无向图 $G$, 顶点集 $V$, 边集 $E$; $E$ 中元素记为 $(x,y)=(y,x)$ ($x,y\in{}V$), 两个顶点也可以不被边连接. 称 $G$ 为有限图, 若 $E$ 有限. 称 $\tilde{G}=(\tilde{V},\tilde{E})$ 是 $G=(V,E)$ 的子图, 若 $\tilde{V}=V$ 且 $\tilde{E}\subset{}E$ (只删边). 称 $f:V\to\{1,\dots,k\}$ 是 $G$ 的 $k$ 染色, 若对任意边 $(x,y)\in{}E$ 有 $f(x)\neq{}f(y)$; 存在这样的 $f$ 时称 $G$ 可 $k$ 染色.

(0) 考虑 $\{1,\dots,k\}$ 上的离散拓扑. 证明在这个拓扑下 $\{1,\dots,k\}$ 紧致;

(1) 给定图 $G$. 记 $X$ 为所有从 $V$ 到 $\{1,\dots,k\}$ 的函数之集. 证明 $X=\{1,\dots,k\}^{\lvert{}V\rvert}$, 其中 $\lvert{}V\rvert$ 为 $V$ 的基数; 且若 $\{1,\dots,k\}$ 赋离散拓扑, 则 $X$ 在乘积拓扑下紧致;

(2) 对 $F\subset{}E$ 记 $X_F=\{f:V\to\{1,\dots,k\}:f\text{~是子图~}(V,F)\text{~的~}k\text{~染色}\}$. 证明若 $F=\{(x,y)\}$ 只有一条边, 则 $X_F$ 闭;

(3) 证明对任意 $F\subset{}E$, $X_F$ 都闭;

(4) 设 $G$ 的所有有限子图都可 $k$ 染色, $\mathcal{F}=\{X_F:F\subset{}E\text{~有限}\}$. 证明 $\mathcal{F}$ 中有限个元素之交非空, 再证明 $\mathcal{F}$ 中所有元素之交非空;

(5) 证明 de Bruijn-Erdős 定理: 若 $G$ 的任意有限子图都可 $k$ 染色, 则 $G$ 可 $k$ 染色.

2025 年卷 B 题一.
