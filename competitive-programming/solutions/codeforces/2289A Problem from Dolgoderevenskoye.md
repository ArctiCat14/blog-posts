---
tags:
  - math
platform: codeforces
source: https://codeforces.com/contest/2289/problem/A
date: 2026-12-29 21:04
---

# 1 Statement

给定一个正整数 $x$。有一组卡片，对于 $x$ 的每一个正因子 $d$，恰好有一张写着数字 $d$ 的卡片。

两名玩家进行如下游戏。他们轮流操作， Artem 先手。每次操作，玩家都必须从卡片集合中移除一张卡片。
- 第一次操作时， Artem 可以移除任意一张卡片。
- 此后的每次操作中，玩家必须移除与上一名玩家移除的卡片数字奇偶性相反的卡片。
- 无法操作的玩家输掉游戏。
判断 Artem 是否能获胜。

---
# 2 Solution

设奇数因子为 $a$ 个，偶数因子为 $b$ 个。则只有在 $a=b$ 时 Artem 会输掉比赛。
将 $x$ 分解为
$$x=2^k\cdot m$$
其中 $m$ 为奇数因子。
设 $m$ 有 $d$ 个正因子，那么 $a=d$，$b=k\cdot d$。 
当且仅当 $k=1$ 时 Artem 会输掉比赛。
