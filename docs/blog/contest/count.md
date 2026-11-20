---

title: 数数
date: 2026-11-20
category: 竞赛

---

闲话

我觉得在noip赛前训这个是个坏主意，整理这个更是个坏完了的主意

但是赛前要放松心情！所以写一下应该也没啥

noip应该不会考ln,exp吧

本文目标是将笔者在不同地方学到的经典容斥统一

---

很强大的艾弗森记号

$\bigwedge_i^m A_i=\prod_i^m[A_i]=\prod_i^m(1-[\neg A_i])=\sum_{T\subseteq\{1,...,m\}}(-1)^{|T|}\prod_{i \in T}[\neg A_i]$

$\bigvee_i^m A_i=1-\prod_i^m[\neg A_i]=1-\prod_i^m(1-[A_i])=1+\sum_{T\subseteq\{1,...,m\}}(-1)^{|T|-1}\prod_{i \in T}[A_i]=\sum_{\emptyset \subset T\subseteq\{1,...,m\}}(-1)^{|T|-1}\prod_{i \in T}[A_i]$

---

证明容斥系数正确经典方法是，考虑对于每一种方案，他被统计到的方案数加和为1.

---

例题:

体育测试，不等关系，CSP-S2025 员工招聘 

员工招聘

首先我们希望这个可选集合是一直扩大的，并且我们希望我们总贡献形如若干个独立位置的艾普森记号相乘，我们在结束之后再分配随意选的位置。

---

DAG容斥

Q1: 给定一张无向图，有多少种保留边的方案数是的原图为一棵树。

$f_S=\sum_{\emptyset \subset T\subset S} f_{S\setminus T} \times g(S\setminus T,T) \times (-1)^{|T|-1}$

$g(S \setminus T,T)$ 表示选边的贡献

先想想这个容斥系数为什么对，整体的思路就是，每次剥最外层的度数为1的叶子。对于一个$S$,我们肯定可以找出来他的叶子集合 $T_0$ 考虑这个方案对 $S$ 贡献了多少次，我们只需要保证这个方案对 $S$ 的贡献总和是1即可。

考虑 $T_0$ 的每个非空真子集，我们都在某个 $T$ 中枚举到并向 $S$ 转移，贡献总和是 $\sum_{k=1}^n (-1)^{k-1} \binom{n}{k}=1$

从艾弗森记号方向来推导这个模型，考虑对于一个合法方案，我们设他的叶子集合为 $LF$，我们希望他的容斥系数为1，
$$
\begin{aligned}
[LF\ is\ exact\ leaf\ set]&=\prod_{x \in LF}[x\ is\ leaf]\prod_{x\not\in LF}[x\ is\ not\ leaf]\\
&=\prod_{x \in LF}[x\ is\ leaf]\prod_{x\not\in LF}(1-[x\ is \ leaf])\\
&=\prod_{x \in LF}[x\ is\ leaf]\sum_{T\subseteq N\setminus LF}(-1)^{|T|}\prod_{x\in T}[x\ is \ leaf]\\
&=\sum_{T\subseteq N\setminus LF}(-1)^{|T|}\prod_{x\in LF\vee x\in T}[x\ is\ leaf]
\end{aligned}
$$

因为 $[x\ is\ leaf]$ 可以在转移过程中很容易的保证，我们进行一下换元，$T'$ 为原来的 $LF\cup T$ 再带上转移系数

$$
\begin{aligned}
\sum_{\emptyset\subset LF\subseteq N \setminus {S_0}} g(S_0,LF)[LF\ is\ exact\ leaf\ set]
&=\sum_{\emptyset\subset LF\subseteq N \setminus {S_0}} \sum_{T\subseteq N\setminus S_0\setminus LF}(-1)^{|T|}g(S_0,LF \cup T)\\
&=\sum_{\emptyset\subset T'\subseteq N \setminus {S_0}} g(S_0,T')\sum_{\emptyset\subseteq T\subset T'} (-1)^{|T|}\\
% &=\sum_{\emptyset\subset T'\subseteq N \setminus {S_0}} g(S_0,T')(0-(-1)^T)\\
&=\sum_{\emptyset\subset T'\subseteq N \setminus {S_0}} g(S_0,T')(-1)^{|T'|-1}
\end{aligned}
$$

赢了！

<!-- $f_S=\sum_{LF\subset S}f_S\times g(S\setminus LF,LF)[LF\ is\ exact\ leaf\ set]=\sum_{LF\subset S}f_S\times g(S\setminus LF,LF)[\{x\ is\ leaf\}=LF]$ -->

---

<!-- 斯特林数

这个

---

二项式反演

以恰好和钦定为例

设 $f_x$ 为恰好选出 $x$ 个位置的方案数，$g_x$ 为钦定 $x$ 个位置的方案数

则 $g_x=$

---

分步转移 我也不知道该参考什么了 好像光2026山东省队集训就考了若干次 -->



<!-- --- -->

<!-- 其实本文论证在很多地方都是不完善的，因为我们并没有考虑不合法的方案被计数成什么样了 -->

<!-- --- -->

参考 gzy 一类图论相关状压 DP 的常见解法

参考 do-while-true 课件 & shanlunjiajian 课件

参考 ty_mxzhn 《我不会容斥》 《我会容斥》