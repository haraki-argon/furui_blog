---
title: Frattini引理
date: 2025-11-13 19:10:51
tags: [数学,代数,群论]
mathjax: true
---

> **Frattini 引理**
>
> $G$ 是一个群，$H$ 是其一个正规子群，$S$ 是 $H$ 的一个 Sylow-p 子群. 那么
> $$
> G=HN_G(S)
> $$

**证明**. 考虑 $G$ 在 $S$ 的共轭子群集上的共轭作用，可以限制在 $H$ 上. 由于 $S$ 是 $H$ 的 Sylow-p 子群，由Sylow 第二定理，我们知道 $H$ 在 $S$ 上的作用是传递的. 于是
$$
\begin{align}
\forall g \in G,\exists h \in H \text{ s.t. }g\cdot S=h\cdot S& \implies h^{-1} g \in \text{Stab}(S)=N_G(S)\\\\
&\implies g\in H N_G(S)\\\\
&\implies G=H N_G(S).
\end{align}
$$

## 一些应用

>$H$ 是 $G$ 的 Sylow-p 子群，那么
>$$
>N_G(H)=N_G(N_G(H))
>$$

在 Frattini 引理中取 $G\leftarrow N_G(N_G(H))$，$H\leftarrow N_G(H)$，$S\leftarrow H$，得到
$$
N_G(N_G(H))=N_G(H)N_{N_G(N_G(H)}(H)=N_G(H)
$$
