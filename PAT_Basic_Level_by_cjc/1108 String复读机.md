# 1108 String复读机

**时间限制**: 400 ms
**内存限制**: 67108864 KB
**代码长度限制**: 16 KB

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

- 给定一个字符串，统计其中 'S', 't', 'r', 'i', 'n', 'g' 这 6 个字符的出现次数，
- 然后按照 "String" 的顺序循环输出这些字符，用完为止。
- （注意大小写：S 大写，其余字母小写）

### 代码流程说明

1. 读取输入字符串 s。
2. 初始化 6 个计数器 cntS、cntT、cntR、cntI、cntN、cntG 均为 0。
3. 遍历 s 中的每个字符 ch，用 ASCII 码判断：83（S）累加 cntS，116（t）累加 cntT，114（r）累加 cntR，105（i）累加 cntI，110（n）累加 cntN，103（g）累加 cntG，其它字符忽略。
4. 只要 6 个计数器中还有大于 0 的，就按 "String" 顺序进行一轮输出：cntS 大于 0 则追加 "S" 并减 1，cntT 大于 0 则追加 "t" 并减 1，依次处理 r、i、n、g，然后进入下一轮。
5. 所有计数器归零后，输出拼接好的结果字符串 result。

### 代码实现

```cj
// 题目编号：1108  String复读机
// 解题思路：
//   给定一个字符串，统计其中 'S', 't', 'r', 'i', 'n', 'g' 这 6 个字符的出现次数，
//   然后按照 "String" 的顺序循环输出这些字符，用完为止。
//   （注意大小写：S 大写，其余字母小写）

import std.env.*
import std.convert.*

main() {
    let s = getStdIn().readln().getOrThrow()  // 读取输入字符串

    // 统计 6 个目标字符的出现次数
    var cntS: Int64 = 0   // 字符 'S' 的个数（ASCII 83）
    var cntT: Int64 = 0   // 字符 't' 的个数（ASCII 116）
    var cntR: Int64 = 0   // 字符 'r' 的个数（ASCII 114）
    var cntI: Int64 = 0   // 字符 'i' 的个数（ASCII 105）
    var cntN: Int64 = 0   // 字符 'n' 的个数（ASCII 110）
    var cntG: Int64 = 0   // 字符 'g' 的个数（ASCII 103）

    for (ch in s) {
        // 用 ASCII 码判断字符
        if (ch == 83) { cntS++ }
        else if (ch == 116) { cntT++ }
        else if (ch == 114) { cntR++ }
        else if (ch == 105) { cntI++ }
        else if (ch == 110) { cntN++ }
        else if (ch == 103) { cntG++ }
    }

    // 按 "String" 顺序循环输出，直到所有字符用完
    var result = ""
    while (cntS > 0 || cntT > 0 || cntR > 0 || cntI > 0 || cntN > 0 || cntG > 0) {
        if (cntS > 0) { result += "S"; cntS-- }
        if (cntT > 0) { result += "t"; cntT-- }
        if (cntR > 0) { result += "r"; cntR-- }
        if (cntI > 0) { result += "i"; cntI-- }
        if (cntN > 0) { result += "n"; cntN-- }
        if (cntG > 0) { result += "g"; cntG-- }
    }
    println(result)
}
```

### 代码流程图

```mermaid
flowchart TD
  A[开始] --> B[读取字符串 s]
  B --> C[初始化 6 个计数器]
  C --> D{还有未遍历的字符?}
  D -- 是 --> E[取字符 ch]
  E --> F{匹配目标字符?}
  F -- 是 --> G[对应计数加 1]
  F -- 否 --> D
  G --> D
  D -- 否 --> H{任一计数大于 0?}
  H -- 是 --> I[按 String 顺序依次输出并减计数]
  I --> H
  H -- 否 --> J[输出 result]
  J --> K[结束]
```

### 解题流程图

```mermaid
flowchart TD
  A[开始] --> B[读入字符串]
  B --> C[统计 6 个目标字符次数]
  C --> D[按 String 顺序循环输出]
  D --> E[输出结果]
  E --> F[结束]
```
