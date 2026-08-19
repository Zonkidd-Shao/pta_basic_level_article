# 1043 输出PATest

**时间限制**: 400 ms
**内存限制**: 67108864 KB
**代码长度限制**: 16 KB

---

### 题目描述

给定一个长度不超过 $$10^4$$ 的、仅由英文字母构成的字符串。请将字符重新调整顺序，按 `PATestPATest....` 这样的顺序输出，并忽略其它字符。当然，六种字符的个数不一定是一样多的，若某种字符已经输出完，则余下的字符仍按 PATest 的顺序打印，直到所有字符都被输出。

### 输入格式：

输入在一行中给出一个长度不超过 $$10^4$$ 的、仅由英文字母构成的非空字符串。

### 输出格式：

在一行中按题目要求输出排序后的字符串。题目保证输出非空。

### 输入样例：

```in
redlesPayBestPATTopTeePHPereatitAPPT
```

### 输出样例：

```out
PATestPATestPTetPTePePee
```

### 解题思路

- 统计字符串中字符P、A、T、e、s、t各自出现的次数；
- 按"PATest"的顺序循环输出，每轮依次输出这6个字符中仍有剩余的字符，直到全部输出完毕。

### 代码流程说明

1. 读取字符串 s，初始化六个计数器 cntP、cntA、cntT、cnte、cnts、cntt 为 0。
2. 遍历字符串每个字符，按 ASCII 码（P=80、A=65、T=84、e=101、s=115、t=116）分别累加对应的计数器。
3. 定义空字符串 sb 用于拼接输出结果。
4. while 循环条件为六个计数器中任意一个大于 0，即还有字符未输出。
5. 每轮按 P、A、T、e、s、t 的顺序，逐个判断：若某字符计数大于 0，则向 sb 追加该字符并将计数减 1。
6. 循环结束后用 `println(sb)` 输出结果。

### 代码实现

```cj
// 题目编号：1043 输出PATest
// 题目名称：输出PATest
// 解题思路：统计字符串中字符P、A、T、e、s、t各自出现的次数；
//           按"PATest"的顺序循环输出，每轮依次输出这6个字符中仍有剩余的字符，直到全部输出完毕。

import std.env.*
import std.convert.*

main() {
    let s = getStdIn().readln().getOrThrow()
    
    // 统计6个目标字符的出现次数，分别对应 P、A、T、e、s、t
    var cntP: Int64 = 0
    var cntA: Int64 = 0
    var cntT: Int64 = 0
    var cnte: Int64 = 0
    var cnts: Int64 = 0
    var cntt: Int64 = 0
    
    // 遍历字符串，统计各字符出现次数
    for (ch in s) {
        if (ch == 80) { cntP++ }       // 'P' ASCII=80
        else if (ch == 65) { cntA++ }  // 'A' ASCII=65
        else if (ch == 84) { cntT++ }  // 'T' ASCII=84
        else if (ch == 101) { cnte++ } // 'e' ASCII=101
        else if (ch == 115) { cnts++ } // 's' ASCII=115
        else if (ch == 116) { cntt++ } // 't' ASCII=116
    }
    
    var sb = ""  // 用于拼接输出结果
    
    // 循环输出，直到所有字符都输出完毕
    while (cntP > 0 || cntA > 0 || cntT > 0 || cnte > 0 || cnts > 0 || cntt > 0) {
        // 每轮按 PATest 的顺序依次输出，有剩余的就输出一个
        if (cntP > 0) { sb += "P"; cntP-- }
        if (cntA > 0) { sb += "A"; cntA-- }
        if (cntT > 0) { sb += "T"; cntT-- }
        if (cnte > 0) { sb += "e"; cnte-- }
        if (cnts > 0) { sb += "s"; cnts-- }
        if (cntt > 0) { sb += "t"; cntt-- }
    }
    
    println(sb)
}
```

### 代码流程图

```mermaid
flowchart TD
  A[开始] --> B[读取字符串s]
  B --> C[初始化六个计数器]
  C --> D[遍历统计PATest各字符个数]
  D --> E[拼接串sb置空]
  E --> F{还有字符未输出?}
  F -- 是 --> G[按PATest顺序各输出一个剩余字符]
  G --> F
  F -- 否 --> H[输出sb]
  H --> I[结束]
```

### 解题流程图

```mermaid
flowchart TD
  A[开始] --> B[读入字符串]
  B --> C[统计P A T e s t出现次数]
  C --> D[按PATest顺序循环输出]
  D --> E{全部输出完?}
  E -- 否 --> D
  E -- 是 --> F[输出结果]
  F --> G[结束]
```
