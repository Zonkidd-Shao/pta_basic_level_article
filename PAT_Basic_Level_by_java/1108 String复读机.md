# 1108 String复读机

---

### 题目描述

给定一个长度不超过 $$10^4$$ 的、仅由英文字母构成的字符串。请将字符重新调整顺序，按 `StringString....` （注意区分大小写）这样的顺序输出，并忽略其它字符。当然，六种字符的个数不一定是一样多的，若某种字符已经输出完，则余下的字符仍按 `String` 的顺序打印，直到所有字符都被输出。例如 `gnirtSSs` 要调整成 `StringS` 输出，其中 `s` 是多余字符被忽略。

### 输入格式

输入在一行中给出一个长度不超过 $$10^4$$ 的、仅由英文字母构成的非空字符串。

### 输出格式

在一行中按题目要求输出排序后的字符串。题目保证输出非空。

### 输入样例

```in
sTRidlinSayBingStrropriiSHSiRiagIgtSSr
```

### 输出样例

```out
StringStringSrigSriSiSii
```

### 解题思路

- 遍历输入字符串，统计"S"、"t"、"r"、"i"、"n"、"g"每个字符的出现次数。
- 循环按"S"→"t"→"r"→"i"→"n"→"g"的顺序输出，
- 每轮只输出该字符还有剩余的部分，直到所有字符都输出完毕。
- 需要注意：S是大写字母，其余5个字母是小写字母。

### 代码流程说明

1. 统计"String"中各字符的出现次数（注意大小写：S大写，其余小写）
2. 其他字符忽略不计
3. 按"String"的顺序循环输出，直到所有字符都被用完

### 代码实现

```java
/*
 * 1108 String复读机
 * 
 * 题目描述：
 *     给定一个字符串，从中提取出所有的'S'、't'、'r'、'i'、'n'、'g'字符
 *     （注意大小写敏感，S大写，其余字母小写），
 *     然后按照"String"的顺序循环输出，直到所有字符被用完。
 *     例如：有2个S、3个t、1个r，则输出"StStrSt..."。
 * 
 * 实现原理：
 *     解题思路：
 *         1. 遍历输入字符串，统计"S"、"t"、"r"、"i"、"n"、"g"每个字符的出现次数。
 *         2. 循环按"S"→"t"→"r"→"i"→"n"→"g"的顺序输出，
 *            每轮只输出该字符还有剩余的部分，直到所有字符都输出完毕。
 *         3. 需要注意：S是大写字母，其余5个字母是小写字母。
 *     时间复杂度：O(len(s) + 输出长度)，空间复杂度：O(1)。
 */
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;

public class Main {
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        String s = br.readLine();
        
        // 统计"String"中各字符的出现次数（注意大小写：S大写，其余小写）
        int countS = 0, countt = 0, countr = 0, counti = 0, countn = 0, countg = 0;
        
        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            if (c == 'S') countS++;
            else if (c == 't') countt++;
            else if (c == 'r') countr++;
            else if (c == 'i') counti++;
            else if (c == 'n') countn++;
            else if (c == 'g') countg++;
            // 其他字符忽略不计
        }
        
        StringBuilder sb = new StringBuilder();
        // 按"String"的顺序循环输出，直到所有字符都被用完
        while (countS > 0 || countt > 0 || countr > 0 || counti > 0 || countn > 0 || countg > 0) {
            if (countS > 0) { sb.append('S'); countS--; }
            if (countt > 0) { sb.append('t'); countt--; }
            if (countr > 0) { sb.append('r'); countr--; }
            if (counti > 0) { sb.append('i'); counti--; }
            if (countn > 0) { sb.append('n'); countn--; }
            if (countg > 0) { sb.append('g'); countg--; }
        }
        
        System.out.println(sb.toString());
    }
}
```

### 代码流程图

```mermaid
flowchart TD
A["开始&quot;"]
    A --> B
B["读取输入&quot;"]
    B --> C
C{"c == 'S') countS++;&quot;"}
    C --> D
D["输出结果&quot;"]
    D --> E
E["结束&quot;"]
```

### 解题流程图

```mermaid
flowchart TD
A["读入数据&quot;"]
    A --> B
B["遍历输入字符串，统计&quot;S&quot;、&quot;t&quot;、&quot;r&quot;、&quot;i&quot;、&quot;n&quot;、&quot;g&quot;每个字符的出现&quot;"]
    B --> C
C["循环按&quot;S&quot;→&quot;t&quot;→&quot;r&quot;→&quot;i&quot;→&quot;n&quot;→&quot;g&quot;的顺序输出，&quot;"]
    C --> D
D["每轮只输出该字符还有剩余的部分，直到所有字符都输出完毕。&quot;"]
    D --> E
E["需要注意：S是大写字母，其余5个字母是小写字母。&quot;"]
    E --> F
F["输出结果&quot;"]
    F --> G
G["结束&quot;"]
```
