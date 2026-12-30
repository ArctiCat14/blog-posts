---
tags:
  - greedy
platform: codeforces
source: https://codeforces.com/contest/2301/problem/C
date: 2026-12-30 09:57
---

# 1 Statement

给定一个长度为 $n$ 的数组 $a\ (0\leq a_i< 2^{20})$，和一个正整数 $k$。
从 $a$ 中找到一个长度为 $k$ 的子序列 $b$，那么它的权值 $x$ 为
$$(b_1|b_2|\cdots|b_k)-(b_1\&b_2\&\cdots\&b_k)$$
求这个值的最小值。

---
# 2 Solution

最终权值的二进制位分为两种情况
$$\operatorname{bit}_i(x)=\begin{cases}0 & \forall b_j\in b,\operatorname{bit}_i(b_j)=1\vee \forall b_j\in b,\operatorname{bit}_i(b_j)=0\\1 & (\text{otherwise})\end{cases}$$
我们可以人为给定一个掩码 $\mathrm{mask}$，定义 $\mathrm{mask}$ 上的位为 $1$ 表示每个数字 $b_i$ 上的这一位可以任意取值。
遍历 $a$ 中所有数字 $a_i$，每个数字产生一个特征值
$$v=a_i \& (\neg\mathrm{mask})$$
若某个特征值的出现次数大于等于 $k$，那么可以取一个长度为 $k$ 的子序列 $b$ ，它的可能权值为 $\mathrm{mask}$。
增加第 $i$ 位的限制，可以减少代价 $2^i$，这启发我们从高位到低位进行贪心。
最开始规定所有位可以取任意值，从高位开始逐位遍历：尝试将这一位置为 $0$，若不存在某个特征值出现次数大于等于 $k$，则需要将该位置为 $1$。




