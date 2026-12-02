---
tags:
  - combinatorics
platform: atcoder
source: https://atcoder.jp/contests/abc468/tasks/abc468_g
date: 2026-07-26T14:58:00
---

# 1 Statement

给一个整数 $N$ 和由 `o` 和 `x` 组成的长度为 $N$ 的字符串 $S$。
找到满足以下条件的排列 $P=(1, 2, \dots, N)$ 的数量 $\pmod{998244353}$。
$\forall k = 1, 2, \dots, N$，以下两个条件**等价**：
1. $S_k =$`o`。
2. $P$ 包含 $(1, 2, \dots, k)$ 的一个排列作为连续子序列。

---
# 2 Solution

排列 $P$ 总是包含数字 $(1)$ 和数字 $(1,2,\dots,N)$ 作为连续子序列。
因此，当 $S_1=$`x` 或 $S_N=$`x` 时答案为 $0$。

设字符串 $S$ 中所有字符 `o` 出现的位置为
$$1=A_1<A_2<\cdots<A_M=N$$
可以证明，相邻的两个 `o` 构成的形如 `oxx...xo` 的子问题是相互独立的。

>[!proof]
>考虑相邻的两个位置 $A_{i-1}$ 和 $A_i$。
>由于 $S_{A_{i-1}} =$`o`，数字 $(1,2,\dots,A_{i-1})$ 必须构成一个连续子序列。
>因此可以把这个子序列作为一个整体 $B$。
>对于任意 $A_{i-1}<k\leq A_i$，数字 
>$$(1,2,\dots,k)$$
>是否能构成一个连续子序列，等价于数字
>$$(B,A_{i-1}+1,\dots,k)$$
>是否能构成一个连续子序列，与 $B$ 中内部排列方式无关。
>将 $B$ 编号为 $1$，其余元素编号为 $2,3,\dots,A_i-A_{i-1}+1$，则问题转化为一个长度为
>$$A_{i}-A_{i-1}+1$$
>的子问题。
>

设 $d_n$ 为以长度为 $n$ 的形如 `oxx...xo` 的字符串为条件的合法排列数。
整个问题的答案就为
$$\prod_{i=2}^{M}d_{A_{i}-A_{i-1}+1}$$

排列 $P=(1,2,\dots,N)$ 共有 $N!$ 个。
对于任意排列 $P$，设 $k$ 为排列中存在 $(1,2,\dots,k)$ 作为连续子序列的最小整数，$k\geq 2$。
对于任意排列 $P$，它们的 $k$ 的取值是唯一的，因此可以根据 $k$ 的取值对所有排列进行分类。
对于最小值恰好为 $k$ 的排列，其总数为 $d_k(N - k + 1)!$。
因此 $N!=\sum_{k=2}^{N}d_k(N-k+1)!$ 成立。根据该等式可以求出所有的 $d_2,d_3,\dots,d_N$。
将 $k = N$ 时的项单独提出，得
$$N!=d_N+\sum_{k=2}^{N-1}d_k(N-k+1)!$$
得递推式
$$\boxed{d_n=N!-\sum_{k=2}^{N-1}d_k(N-k+1)!}$$
其中
$$d_2=2$$


```cpp
void solve() {
    int n;
    cin >> n;
    string s;
    cin >> s;
    if (s[0] == 'x' || s[n - 1] == 'x') {
        cout << "0\n";
        return;
    }
    vector<ll> d(n + 1);
    for (int i = 2; i <= n; i++) {
        d[i] = fact[i];
        for (int j = 2; j < i; j++) {
            d[i] = ((d[i] - d[j] * fact[i - j + 1] % MOD) % MOD + MOD) % MOD;
        }
    }
    ll ans = 1;
    int prev = 0;
    for (int i = 1; i < n; i++) {
        if (s[i] == 'o') {
            ans = ans * d[i - prev + 1] % MOD;
            prev = i;
        }
    }
    cout << ans << '\n';
}
```
