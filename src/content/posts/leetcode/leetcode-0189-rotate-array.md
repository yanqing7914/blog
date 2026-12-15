---
title: "力扣 189. 轮转数组：我的解法错在哪四个地方"
pubDatetime: 2026-12-15T16:46:05+08:00
category: leetcode
draft: false
tags:
  - 刷题
  - 数组
  - C++
description: 一份写错的轮转数组代码，逐个拆出四个问题：引用没绑定、vector 没开空间、void 函数 return、下标偏移写错，再加上 k 大于 n 的边界。
problems:
  - id: 189
    title: 轮转数组
    difficulty: 中等
    url: https://leetcode.cn/problems/rotate-array/
---

力扣第 189 题：把数组里的元素向右轮转 `k` 个位置。`nums = [1,2,3,4,5,6,7]`、`k = 3` 时，结果是 `[5,6,7,1,2,3,4]`。函数返回 `void`，要求直接修改 `nums`。

我的思路是开一个新数组：先把最后 `k` 个数放到前面，再把剩下的数接在后面。思路没问题，但代码写出来是这样的：

```cpp
class Solution {
public:
    void rotate(vector<int>& nums, int k) {
        int n = (int)nums.size();
        vector<int>& res;
        for (int i = 0; i < k; i++) {
            res[i] = nums[n - k + i];
        }
        for (int i = k; i < n; i++) {
            res[i] = nums[i];
        }
        return res;
    }
};
```

一共有四个问题。前两个让它编译不通过，后两个会让结果算错。

## 问题 1：`vector<int>& res;` 不能带 `&`

`&` 表示「它是某个已有数组的别名」。引用必须在声明时绑定到一个已经存在的对象，这里什么都没绑定，编译直接报错：引用变量需要初始化。

`res` 是要在函数里**新建**、用来存结果的数组，不是别人的别名，所以不能是引用。

规律是：**参数一般带 `&`，函数里新建的变量不带**。`nums` 是外面传进来的，带 `&` 才能直接改到原数组；`res` 是自己造的，自己就是存数据的地方。

## 问题 2：`res` 没有开空间

就算去掉 `&`，写成 `vector<int> res;`，它也是一个空数组，长度是 0。接着 `res[i] = ...` 访问的是不存在的位置，越界了。

`vector` 的 `[]` 不检查越界，所以这种错误不一定当场崩溃，可能悄悄写坏别的内存。

要先指定长度：

```cpp
vector<int> res(n);    // n 个格子，初值都是 0
```

或者不用下标，改成 `push_back` 往后追加。

## 问题 3：`void` 函数不能 `return res`

返回类型是 `void`，意思是不返回任何值，所以 `return res;` 编译报错。

这题要求原地修改。LeetCode 检查的是调用结束后 `nums` 里的内容，不看返回值。参数是 `vector<int>& nums`，带 `&` 就是为了让函数能直接改原数组。所以最后要把结果写回去：

```cpp
nums = res;
```

和第 283 题移动零是同一类题。

## 问题 4：第二个循环的下标错了

```cpp
for (int i = k; i < n; i++) {
    res[i] = nums[i];      // 错，应该是 nums[i - k]
}
```

用 `nums = [1,2,3,4,5,6,7]`、`k = 3` 推一遍。

第一个循环（`i = 0, 1, 2`）是对的：

| i | res[i] = nums[n-k+i] | 值 |
| :---: | :---: | :---: |
| 0 | nums[4] | 5 |
| 1 | nums[5] | 6 |
| 2 | nums[6] | 7 |

最后 3 个数被搬到了前面。

第二个循环（`i = 3..6`），我写的是 `nums[i]`：

| i | res[i] = nums[i] | 值 |
| :---: | :---: | :---: |
| 3 | nums[3] | 4 |
| 4 | nums[4] | 5 |
| 5 | nums[5] | 6 |
| 6 | nums[6] | 7 |

结果是 `[5,6,7,4,5,6,7]`：`5,6,7` 出现两次，`1,2,3` 丢了。

前 `n - k` 个数 `1,2,3,4` 要整体往后挪 `k` 位，放到 `res[3..6]`。所以 `res[i]` 应该取原数组里往前 `k` 位的那个数，也就是 `nums[i - k]`：

| i | res[i] = nums[i-k] | 值 |
| :---: | :---: | :---: |
| 3 | nums[0] | 1 |
| 4 | nums[1] | 2 |
| 5 | nums[2] | 3 |
| 6 | nums[3] | 4 |

## 还有一个边界：k 可能比 n 大

题目里 `k` 可以大于数组长度，比如 `nums = [1,2]`、`k = 3`。每轮转 `n` 次就回到原样，所以轮转 3 次和轮转 1 次效果一样。

不处理的话，`n - k + i = 2 - 3 + 0 = -1`，访问 `nums[-1]` 就越界了。开头加一行：

```cpp
k %= n;
```

## 改好的代码

```cpp
class Solution {
public:
    void rotate(vector<int>& nums, int k) {
        int n = (int)nums.size();
        k %= n;                              // k 可能比 n 大
        vector<int> res(n);                  // 新建数组，不带 &，先开好 n 格
        for (int i = 0; i < k; i++)
            res[i] = nums[n - k + i];        // 最后 k 个数放到前面
        for (int i = k; i < n; i++)
            res[i] = nums[i - k];            // 前 n-k 个数往后挪 k 位
        nums = res;                          // 写回原数组，不 return
    }
};
```

两个循环也可以合成一个。原来下标 `i` 的数，轮转后去到 `(i + k) % n`：

```cpp
for (int i = 0; i < n; i++)
    res[(i + k) % n] = nums[i];
```

`% n` 让超出末尾的下标绕回开头。`i = 4` 时 `(4 + 3) % 7 = 0`，数字 5 去了第 0 位。

时间 $O(n)$，额外空间 $O(n)$。

## 四个问题汇总

| 问题 | 原写法 | 改成 | 后果 |
| --- | --- | --- | --- |
| 引用没绑定 | `vector<int>& res;` | `vector<int> res(n);` | 编译错误 |
| 没开空间 | `vector<int> res;` | `vector<int> res(n);` | 越界写入 |
| void 函数返回值 | `return res;` | `nums = res;` | 编译错误 |
| 下标偏移 | `nums[i]` | `nums[i - k]` | 结果错误 |
| k 大于 n | 无 | `k %= n;` | 越界读取 |

前三个都是 C++ 语法层面的问题：什么时候用引用、`vector` 要先开空间才能用下标、`void` 函数靠参数传出结果。最后两个才是算法本身的问题。

题目的进阶要求是额外空间 $O(1)$，不开 `res` 数组，经典做法是三次反转。这个还没看，后面补。
