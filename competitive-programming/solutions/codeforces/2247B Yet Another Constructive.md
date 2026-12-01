---
tags:
  - prefix-array
platform: codeforces
source: https://codeforces.com/problemset/problem/2247/B
date: 2026-09-14T20:18:00
---

# 1 Statement

给定三个整数 $n, k, m$，且 $1\leq k\leq n$。

定义一个长度为 $n$ 的序列 $a$ 是一个好序列，当且仅当这个序列：
- 存在 $l, r$ 满足 $1\leq l\leq r\leq n,\ r - l + 1 = k$ 且 $\sum_{i=l}^{r}a_i$ 可以被 $m$ 整除。
- 不存在 $l, r$ 满足 $1\leq l \leq r \leq n,\ r - l + 1 < k$ 且 $\sum_{i=l}^{r} a_i$ 可以被 $m$ 整除。
- $1\leq a_i\leq 10^{18}$

找到满足该条件的序列 $a$。

---
# 2 Solution

定义 $\mathrm{pre}_i = \sum_{j=1}^{i}a_j,\ \mathrm{pre}_0=0$。

任意一个区间和可以通过前缀和表示，即 $\sum_{i=l}^{r}a_i=\mathrm{pre}_r - \mathrm{pre}_{l-1}$。

那么，如果一个区间的和可以被 $m$ 整除就可以表示为
$$\sum_{i=l}^{r}a_i=\mathrm{pre}_r-\mathrm{pre}_{l-1}=0\pmod{m}$$
即
$$\mathrm{pre}_r=\mathrm{pre}_{l-1} \pmod{m}$$
也就是说，一个区间的和不能被 $m$ 整除当且仅当该区间内不存在两个前缀和在模 $m$ 意义下相等。
由于 $1\leq a_i$，根据鸽巢原理，一个区间中不存在任意子区间的和能被 $m$ 整除的最大长度为 $m - 1$。

由于 $1\leq k \leq n$，因此 $k>m$ 时无解。
其余情况只需要构造形如
$$[m-k+1,1,\dots,1]$$
的序列即可。

