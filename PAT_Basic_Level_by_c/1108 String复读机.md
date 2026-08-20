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

- 题目要求把输入字符串中属于 "String" 这 6 个字母的字符提取出来，按 "S t r i n g" 的顺序循环输出，每轮各输出一个仍在计数的字符，直到全部输出完毕。
- 数据组织：用长度 6 的 count 数组统计 'S'、't'、'r'、'i'、'n'、'g' 六个目标字符各出现多少次，target 数组保存 "String" 的六个字母。
- 统计阶段对输入串每个字符逐一与 6 个目标字符比对，命中则对应计数加一（非目标字符直接忽略）。
- 输出阶段采用"轮询"思想：while 循环里每轮按顺序扫描 count[0..5]，凡计数大于 0 的字符输出一个并减一；用 done 标记本轮是否一个字符都没输出，若是则说明全部输出完毕，循环结束。
- 输出结果不需要空格，字符直接相连成串，最后换行。
- 时间复杂度 O(len × 6)，len 为输入串长度。

### 算法分析

**算法类型**
字符串处理：对字符串进行遍历、分割、匹配、替换等操作，处理字符级别的输入输出

**时间复杂度**
O(len × 6)

**空间复杂度**
O(L)，L 为输入字符串长度

**核心思想**
按顺序循环输出 String 六个字符，直到用完所有字符

**边界情况**
单个字符在一行内可能连续输出多次

---

### 代码流程说明

1. 用 `fgets` 读入整个字符串并去掉行尾换行，初始化 count 数组全 0，target 设为 "String"。
2. 统计：for 循环遍历 str 的每个字符，内层 for 与 target 的 6 个字符比对，命中则 count[j]++ 并跳出内层。
3. 输出：进入 while(1) 循环，每轮先把 done 置 1；再 for 扫描 count[0..5]，若 count[i] > 0 则打印 target[i] 并 count[i]--，同时置 done = 0。
4. 若本轮 done 仍为 1（所有计数已为 0），break 退出循环；最后打印换行符。

### 代码实现

```c
/*
 * 题目：1108 String复读机
 * 实现原理：
 *   统计字符串中'S'、't'、'r'、'i'、'n'、'g'每个字符出现的次数，
 *   然后按"S t r i n g"的顺序循环输出这些字符，直到所有字符都输出完毕。
 *   算法步骤：
 *   1. 读取输入字符串
 *   2. 使用count数组统计每个目标字符的出现次数
 *   3. 循环输出：每次按顺序输出一个非零计数的字符，计数减1
 *   4. 当所有计数都为0时停止
 */
#include <stdio.h>
#include <string.h>

int main() {
    char str[10001];        // 输入字符串
    fgets(str, sizeof(str), stdin);
    str[strcspn(str, "\r\n")] = '\0';
    int count[6] = {0};     // 统计 'S' 't' 'r' 'i' 'n' 'g' 各字符出现次数
    char target[] = "String";
    int len = strlen(str);
    for (int i = 0; i < len; i++) {     // 统计每个目标字符的出现次数
        for (int j = 0; j < 6; j++) {
            if (str[i] == target[j]) {
                count[j]++;
                break;
            }
        }
    }
    while (1) {
        int done = 1;       // 标记是否已全部输出完毕
        for (int i = 0; i < 6; i++) {   // 每轮按 "String" 顺序各输出一个字符
            if (count[i] > 0) {
                done = 0;
                printf("%c", target[i]);
                count[i]--;
            }
        }
        if (done) break;    // 所有字符输出完毕则结束
    }
    printf("\n");
    return 0;
}
```

### 代码流程图

```mermaid
flowchart TD
    Start["开始"] --> Read["fgets 读入字符串 str"]
    Read --> Count["count 数组清零"]
    Count --> Stat{"i < strlen(str)？"}
    Stat -- 是 --> Match{"str[i] 等于 target 中某个字符？"}
    Match -- 是 --> Inc["对应 count 加一"]
    Inc --> Stat
    Match -- 否 --> Stat
    Stat -- 否 --> Loop["进入 while 循环，done = 1"]
    Loop --> Scan{"j 从 0 到 5？"}
    Scan -- 是 --> Has{"count[j] > 0？"}
    Has -- 是 --> Print["输出 target[j]，count[j] 减一，done = 0"]
    Print --> Scan
    Has -- 否 --> Scan
    Scan -- 否 --> Done{"done == 1？"}
    Done -- 否 --> Loop
    Done -- 是 --> Newline["输出换行"]
    Newline --> End["结束"]
```

### 解题流程图

```mermaid
flowchart TD
    Begin["开始"] --> Input["输入字符串"]
    Input --> Tally["统计 String 六个字母各自出现次数"]
    Tally --> Emit["按 S、t、r、i、n、g 顺序每轮各输出一个剩余字符"]
    Emit --> Empty{"是否还有字符未输出？"}
    Empty -- 是 --> Emit
    Empty -- 否 --> Finish["输出完毕，结束"]
```
