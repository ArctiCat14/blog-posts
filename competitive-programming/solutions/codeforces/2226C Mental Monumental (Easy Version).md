---
tags:
  - math
  - greedy
  - binary-search
platform: codeforces
source: https://codeforces.com/problemset/problem/2226/C
date: 2026-11-17 22:10
---

# 1 Statement

定义 $f(c)$ 为任意一个序列 $c=[c_1,c_2,\dots,c_m]$ 通过以下一次操作可以达到的最大的 $\operatorname{mex}(c)$ ：
- 选择一个序列 $b=[b_1, b_2,\dots, b_m]$ 满足 $\forall i\in [1,m], \ b_i \geq 1$
- 将 $c_i$ 变为 $c_i \bmod{b_i}\ ( 1\leq i \leq m)$

给你一个序列 $a$，求出 $f(a)$。

---
# 2 Solution

分析 $x \bmod b$ 的取值：
设 $y = x\bmod b$。
有 $x=kb+y,\ 0\leq y < b$。
如果 $k=0$，有 $y=x$，保持不变。
如果 $k\geq 1$，有 $x\geq b + y > 2y$。得 $x>2y$，由于它们都是整数，有 $x-1\geq 2y$，有
$$y\leq \left\lfloor\frac{x-1}{2}\right\rfloor$$
因此一个数 $x$ 可以变为
$$\boxed{\{x\}\cup\left[0,\left\lfloor\frac{x-1}{2}\right\rfloor\right]}$$

我们可以发现，对于 $f(a)$ 可能的答案 $k$ 如果成立，那么 $k-1$ 也必然成立。
也就是说答案是否合法具有单调性。因此我们可以使用二分答案。

接下来我们需要检查答案 $k$ 是否合法。

使用 multiset 维护未使用的值，从大到小枚举 $x,\ 0\leq x < k$，那么：
1. 如果存在一个值等于 $x$，直接删去这个值。
2. 否则随便选择一个值 $t$，满足 $t>2x$，并删去这个值。
