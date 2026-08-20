# 1108 String复读机

---

### 题目描述

给定一个长度不超过 $$10^4$$ 的、仅由英文字母构成的字符串。请将字符重新调整顺序，按 `StringString....` （注意区分大小写）这样的顺序输出，并忽略其它字符。当然，六种字符的个数不一定是一样多的，若某种字符已经输出完，则余下的字符仍按 `String` 的顺序打印，直到所有字符都被输出。例如 `gnirtSSs` 要调整成 `StringS` 输出，其中 `s` 是多余字符被忽略。

### 输入格式：

输入在一行中给出一个长度不超过 $$10^4$$ 的、仅由英文字母构成的非空字符串。

### 输出格式：

在一行中按题目要求输出排序后的字符串。题目保证输出非空。

### 输入样例：

```in
sTRidlinSayBingStrropriiSHSiRiagIgtSSr
```

### 输出样例：

```out
StringStringSrigSriSiSii
```

### 解题思路

统计字符 S、t、r、i、n、g 的数量。每轮按 `String` 顺序输出仍有剩余的字符，直到六种字符全部输出完。

### 算法分析

统计和输出均为 O(L)，空间复杂度 O(1)。

### 代码流程说明

1. 统计 `String` 六个字符的出现次数，忽略其他字符。
2. 循环按 `String` 顺序输出仍有剩余的字符，并减少对应计数。
3. 六种字符全部输出后结束。

### 代码实现

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s; getline(cin, s);
    const string order = "String";
    int count[256] = {};
    for (unsigned char c : s) ++count[c];
    string result;
    bool remain = true;
    while (remain) {
        remain = false;
        for (char c : order) if (count[(unsigned char)c]) {
            result += c;
            --count[(unsigned char)c];
            remain = true;
        }
    }
    cout << result << '\n';
    return 0;
}
```
### 代码流程图

```mermaid
flowchart TD
    A[开始] --> B[统计 String 六个字符]
    B --> C[按固定顺序循环输出]
    C --> D[减少已输出字符计数]
    D --> E[全部输出后结束]
    E --> F[结束]
```

### 解题流程图

```mermaid
flowchart TD
    A[输入] --> B[按固定顺序循环输出]
    B --> C[减少已输出字符计数]
    C --> D[全部输出后结束]
    D --> E[输出]
```
