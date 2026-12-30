---
tags:
  - greedy
platform: codeforces
source: https://codeforces.com/contest/2301/problem/D
date: 2026-12-30 10:44
---

# 1 Statement

给定长度为 $n$ 的数组 $a$，和长度为 $m$ 的数组 $b$。
最开始得分 $s = 0$，需要进行 $n + m$ 次操作：
- 从非空的 $a$ 或 $b$ 中选择一个数 $x$，并删除他，得分加上 $x$；
- 被选择的数组中的每个数都减去 $x$；
- 没被选择的数组中的每个数都加上 $x$。
求得分最大值。

---
# 2 Solution

设该次操作前从 $a$ 中已经选的数的总和为 $S_a$，同理有 $S_b$。
则此时 $a$ 中的数值变化量 $\Delta_a = S_b-S_a$，同理有 $\Delta_b = S_a-S_b$。规定 $\Delta'$ 为操作后的数值变化量。
假设选择 $a$ 中的某个数 $x'$，它的原值为 $x$，即 $x'=x+\Delta_a$，则
$$\begin{cases}\Delta'_a=\Delta_a-(x+\Delta_a)=-x \\
\Delta'_b=\Delta_b+(x+\Delta_a)=x\end{cases}$$
也就是说，数组中的每个值除了固定贡献他本身外，还贡献了 $-x$ 或 $x$；最后一个被选择的数没有额外贡献。
即每个数 $x_i$ 的贡献为
$$\begin{cases}
2x_i & (\text{下个数选择另一个数组}) \\
x_i & (\text{最后一个被选择}) \\
0 & (\text{下个数选择同一个数组})
\end{cases}$$
按照该规则贪心遍历所有情况即可。
