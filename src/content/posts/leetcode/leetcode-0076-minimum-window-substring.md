---
title: "力扣 76. 最小覆盖子串：滑动窗口与缺口计数"
pubDatetime: 2026-12-14T21:50:35+08:00
category: leetcode
draft: false
tags:
  - 刷题
  - 滑动窗口
  - C++
description: 最小覆盖子串的三种 C++ 解法：枚举起点、滑窗每步扫 128 格，到用 need 记「还欠几个」、missing 记「一共欠几个」把判断降到 O(1)。
problems:
  - id: 76
    title: 最小覆盖子串
    difficulty: 困难
    url: https://leetcode.cn/problems/minimum-window-substring/
---

力扣第 76 题：在 `s` 里找一段最短的连续子串，让它包含 `t` 的所有字符，`t` 里重复的字符也要够数。`s = "ADOBECODEBANC"`、`t = "ABC"` 时答案是 `"BANC"`。找不到就返回空串。

这题和第 3 题一样是变长窗口，区别是第 3 题求最长，这题求最短：窗口一旦合法，就要尽量往里缩。

## 先说两个准备

### 为什么数组开 128

题目里的字符都是英文字母，属于 ASCII。标准 ASCII 的编码范围是 0～127，所以开 128 格，每个字符自己的编码直接当下标：

```
'A' = 65   'a' = 97   '0' = 48   空格 = 32   最大标准 ASCII = 127
```

第 438 题只有小写字母，所以那题开 26 格、用 `c - 'a'` 当下标。这题有大写字母，范围更大，就开 128 格。

### `(unsigned char)` 是转成整数，不是转成字符串

```cpp
int c = (unsigned char)s[r];
```

这一行把字符转成 0～255 的无符号整数，用来当数组下标。

为什么不直接用 `s[r]`？因为 `char` 在很多平台上是有符号的，超过 127 的字节会变成负数：

```
char bad = (char)200;
按 int 打印 bad      : -56
按 unsigned char 打印: 200
```

拿 `-56` 当下标就越界了。这题只有英文字母，不会超过 127，但加上 `(unsigned char)` 是零成本的保险。

真正转字符串的是 `to_string(65)` 得到 `"65"`，或者 `string(1, 'A')` 得到 `"A"`，和这里不是一回事。

## 方案一：枚举起点，往右扩到覆盖为止 $O(m^2)$

对每个起点 `l`，右端往右扩，一旦包含了 `t` 的全部字符就停，因为再扩只会更长。

```cpp
class SolutionBrute {
public:
    string minWindow(string s, string t) {
        int need[128] = {0};
        for (char c : t) need[(unsigned char)c]++;

        int m = (int)s.size();
        int bestStart = 0, bestLen = m + 1;
        for (int l = 0; l < m; l++) {
            int have[128] = {0};
            int missing = (int)t.size();
            for (int r = l; r < m; r++) {
                int c = (unsigned char)s[r];
                if (have[c] < need[c]) missing--;   // 补上一个缺口
                have[c]++;
                if (missing == 0) {
                    if (r - l + 1 < bestLen) { bestStart = l; bestLen = r - l + 1; }
                    break;
                }
            }
        }
        return bestLen == m + 1 ? "" : s.substr(bestStart, bestLen);
    }
};
```

实际跑一遍：

```
l= 0 起点'A'  扩到 r= 5  窗口="ADOBEC" 长6  ← 当前最短
l= 1 起点'D'  扩到 r=10  窗口="DOBECODEBA" 长10
...
l= 8 起点'E'  扩到 r=12  窗口="EBANC" 长5  ← 当前最短
l= 9 起点'B'  扩到 r=12  窗口="BANC" 长4  ← 当前最短
l=10 起点'A'  扩到结尾也凑不齐，放弃
```

`have[c] < need[c]` 才算补缺口：窗口里这个字符已经够数了，再吃一个不算。

浪费在于：每换一个起点，`have` 清零、右端从头扫，相邻起点的窗口大部分重叠，却被重复统计。

## 方案二：滑动窗口，每步扫 128 格 $O(128m)$

改成两个指针都只往右走：右端吃进字符，窗口合法时左端吐出字符。

```cpp
class SolutionCheck {
public:
    string minWindow(string s, string t) {
        int need[128] = {0}, have[128] = {0};
        for (char c : t) need[(unsigned char)c]++;

        auto covered = [&]() {
            for (int i = 0; i < 128; i++)
                if (have[i] < need[i]) return false;
            return true;
        };

        int m = (int)s.size();
        int bestStart = 0, bestLen = m + 1;
        int l = 0;
        for (int r = 0; r < m; r++) {
            have[(unsigned char)s[r]]++;            // 吃进右边
            while (covered()) {                     // 覆盖着就缩
                if (r - l + 1 < bestLen) { bestStart = l; bestLen = r - l + 1; }
                have[(unsigned char)s[l]]--;        // 吐出左边
                l++;
            }
        }
        return bestLen == m + 1 ? "" : s.substr(bestStart, bestLen);
    }
};
```

- `need[c]` 是 `t` 里 `c` 有几个，`have[c]` 是窗口里 `c` 有几个
- `covered()` 检查每种字符是不是都**不少于**需要的数量。用 `<` 不用 `!=`，窗口里多出来的字符不影响覆盖
- `covered` 是 lambda，`[&]` 按引用捕获外面的 `have` 和 `need`，每次调用读到的都是最新的窗口状态。写成 `[=]` 会拷贝一份当时全 0 的数组，永远判断不覆盖

问题出在 `covered()` 每次都扫 128 格。实测 `s` 只有 13 个字符，这一步就比较了 2150 次。

## 方案三：缺口计数 $O(m+n)$（提交版）

只用一个数组 `need` 和一个整数 `missing`。

```cpp
class Solution {
public:
    string minWindow(string s, string t) {
        int need[128] = {0};
        for (char c : t) need[(unsigned char)c]++;
        int missing = (int)t.size();

        int m = (int)s.size();
        int bestStart = 0, bestLen = m + 1;
        int l = 0;
        for (int r = 0; r < m; r++) {
            int c = (unsigned char)s[r];
            if (need[c] > 0) missing--;     // 还欠这个字符，补上
            need[c]--;                      // 吃进 s[r]

            while (missing == 0) {          // 窗口已经包含 t → 尽量缩
                if (r - l + 1 < bestLen) { bestStart = l; bestLen = r - l + 1; }
                int d = (unsigned char)s[l];
                need[d]++;                  // 吐出 s[l]
                if (need[d] > 0) missing++; // 吐掉的是必需字符
                l++;
            }
        }
        return bestLen == m + 1 ? "" : s.substr(bestStart, bestLen);
    }
};
```

### 两个变量

**`need[c]`：窗口还欠几个字符 `c`**

- `need[c] > 0`：还欠这么多个
- `need[c] == 0`：刚好够
- `need[c] < 0`：多出来了，窗口里有但用不上

**`missing`：窗口一共还欠几个字符**

`missing == 0` 就是窗口已经包含了 `t` 的全部字符。它数的是个数不是种类，`t = "AAB"` 时初值是 3。

一开始窗口是空的，所以 `t` 里每个字符各欠一份，一共欠 `t.size()` 个。

### 吃进 `s[r]`：先判断，再改

```cpp
if (need[c] > 0) missing--;
need[c]--;
```

先看这个字符吃之前是不是欠着，欠着就补上一个缺口。然后不管欠不欠，`need[c]` 都减 1。

`t` 里没有的字符，`need` 从 0 一路减成负数，永远不大于 0，所以从不影响 `missing`。

### 吐出 `s[l]`：先改，再判断

```cpp
int d = (unsigned char)s[l];
need[d]++;
if (need[d] > 0) missing++;
```

第一行只是算出这个字符的下标。第二行把欠的数量加回 1。第三行看加完之后是不是欠了：大于 0 说明吐掉的是必需字符，窗口不再合法，`missing` 加 1。

两组判断问的是同一个问题：**这个字符是不是处在欠着的状态**。吃进时看吃之前，吐出时看吐之后。顺序写反，`missing` 就会多算或漏算。

### while 循环：缩短窗口

只要 `missing == 0` 就一直做四件事：记录答案、吐出左端字符、看是否又欠了、左端右移。

**先记录再缩**：进入循环说明当前窗口合法，先记下来。反过来的话，记下的可能是缩完已经不合法的窗口。

**用 while 不用 if**：左边可能连续好几个都是多余字符，要一口气缩过去。

### 实际运行

```
初始 need A= 1 B= 1 C= 1  missing=3

r= 0 吃'A' 吃前need= 1 补缺口  need A= 0 B= 1 C= 1 missing=2
r= 1 吃'D' 吃前need= 0         need A= 0 B= 1 C= 1 missing=2
r= 2 吃'O' 吃前need= 0         need A= 0 B= 1 C= 1 missing=2
r= 3 吃'B' 吃前need= 1 补缺口  need A= 0 B= 0 C= 1 missing=1
r= 4 吃'E' 吃前need= 0         need A= 0 B= 0 C= 1 missing=1
r= 5 吃'C' 吃前need= 1 补缺口  need A= 0 B= 0 C= 0 missing=0
      覆盖 "ADOBEC" 长6  ← 记下
      吐'A' 吐后need= 1 又欠了，停  missing=1
```

`A`、`B`、`C` 吃进时都还欠着，`missing` 从 3 降到 0。`D`、`O`、`E` 不在 `t` 里，不算。吐出 `A` 后又欠了，只缩一格。

```
r= 9 吃'B' 吃前need= 0         need A= 1 B=-1 C= 0 missing=1
r=10 吃'A' 吃前need= 1 补缺口  need A= 0 B=-1 C= 0 missing=0
      覆盖 "DOBECODEBA" 长10
      吐'D' 吐后need=-1 还够，继续缩  missing=0
      覆盖 "OBECODEBA" 长9
      吐'O' 吐后need=-1 还够，继续缩  missing=0
      覆盖 "BECODEBA" 长8
      吐'B' 吐后need= 0 还够，继续缩  missing=0
      覆盖 "ECODEBA" 长7
      吐'E' 吐后need=-1 还够，继续缩  missing=0
      覆盖 "CODEBA" 长6
      吐'C' 吐后need= 1 又欠了，停  missing=1
```

`r=9` 吃进第二个 `B`，吃之前已经不欠了，`need[B]` 变成 -1，表示多了一个。

`r=10` 重新合法后连缩五次。吐 `B` 那一步 `need[B]` 从 -1 回到 0，吐掉的是多出来的那个，窗口里还剩一个，够用。吐到 `C` 才欠上。

```
r=12 吃'C' 吃前need= 1 补缺口  need A= 0 B= 0 C= 0 missing=0
      覆盖 "ODEBANC" 长7
      覆盖 "DEBANC" 长6
      覆盖 "EBANC" 长5  ← 记下
      覆盖 "BANC" 长4  ← 记下
      吐'B' 吐后need= 1 又欠了，停  missing=1

答案 "BANC"
```

### while 每轮执行几次

```
r= 0～4   while 执行了 0 次
r= 5      while 执行了 1 次
r= 6～9   while 执行了 0 次
r=10      while 执行了 5 次
r=11      while 执行了 0 次
r=12      while 执行了 4 次

外层 for 跑了 13 次，内层 while 一共只跑了 10 次
```

大部分时候窗口还不合法，`while` 一次都不进。`while` 每执行一次 `l` 就加 1，`l` 只增不减，所以整个程序里 `while` 总共最多执行 `m` 次。嵌套写法，复杂度仍是线性。

## bestLen 为什么初始化成 m + 1

```cpp
int bestStart = 0, bestLen = m + 1;
...
if (r - l + 1 < bestLen) { bestStart = l; bestLen = r - l + 1; }
...
return bestLen == m + 1 ? "" : s.substr(bestStart, bestLen);
```

`bestLen` 是目前找到的最短合法窗口的长度，和 `bestStart` 一起记录答案的位置。只记两个整数，最后 `substr` 切一次，不用每次更新都拷贝一个字符串。

初值 `m + 1` 同时满足两件事：

- **第一个合法窗口一定能更新它**。任何子串最长是 `m`，必然小于 `m + 1`。如果初值设成 0，`len < 0` 永远不成立，一次都不会更新
- **兼任「没找到过」的标记**。跑完还是 `m + 1`，说明 `s` 里凑不齐 `t`

实测凑不齐的情况：

```
s="a" t="aa"   m=1，bestLen 初值 = 2
循环结束：bestLen=2  等于 m+1，说明一次都没更新过 → 返回空串 ""
```

不能用 `m` 当初值：答案恰好是整个 `s` 时，就分不清「找到了，长度是 `m`」和「没找到」。

求最大值的题（第 3 题、第 11 题）初值用 0 就够；求最小值必须反过来，用一个比所有可能答案都大的数。

## 三个方案对比

| 方案 | 窗口怎么移动 | 怎么判断覆盖 | 时间 |
| --- | --- | --- | :---: |
| 一 | 每个起点重来一次 | 边扩边数 `missing` | $O(m^2)$ |
| 二 | 左右指针都只往右 | 每步扫 128 格 | $O(128m)$ |
| 三 | 左右指针都只往右 | 看 `missing` 是不是 0 | $O(m+n)$ |

方案三的空间是一个 128 格的数组，$O(1)$。

## 这题用到的 C++ 写法

- **`int need[128] = {0}`**：字符编码当下标，`(unsigned char)` 转成非负整数
- **吃进先判断再改，吐出先改再判断**：四行代码维护 `missing`
- **`while` 收缩窗口**：每次执行 `l` 加 1，总次数不超过 `m`
- **`bestLen = m + 1` 当哨兵**：比任何合法长度都大，结尾用它判断有没有找到
- **只记起点和长度**：最后 `s.substr(起点, 长度)` 切一次
- **lambda `[&]`**：按引用捕获，读到的是外面变量的最新值
