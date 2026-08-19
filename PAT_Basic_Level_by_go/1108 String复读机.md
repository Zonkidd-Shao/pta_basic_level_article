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

- 统计字符串中字符 'S'、't'、'r'、'i'、'n'、'g' 的出现次数（注意大小写敏感）。
- 计算这 6 种字符的总数 total。
- 循环按 "String" 的顺序输出，每轮依次输出各字符一次（若还有剩余）。
- 直到所有目标字符输出完毕。
- 时间复杂度 O(len(s))，空间复杂度 O(1)。

### 代码流程说明

1. 初始化标准输入输出，读取输入字符串 s。
2. 遍历字符串，统计每个字符的出现次数存入 map。
3. 定义输出顺序 order = ['S', 't', 'r', 'i', 'n', 'g']。
4. 计算目标字符总数 total。
5. 当 total > 0 时，循环按 order 顺序输出各字符（若 count 大于 0），并递减计数。
6. 输出换行符结束。

### 代码实现

```go
/*
题目：1108 String复读机

解题思路：
给定一个字符串，统计其中字符 'S', 't', 'r', 'i', 'n', 'g' 的出现次数，
然后循环按 "String" 的顺序输出这些字符，直到全部输出完毕。
（注意大小写敏感，'S' 为大写，其余为小写。）
*/

package main

import (
	"bufio"
	"fmt"
	"os"
)

func main() {
	// 初始化标准输入输出
	in := bufio.NewReader(os.Stdin)
	out := bufio.NewWriter(os.Stdout)
	defer out.Flush()

	// 读取输入字符串
	s, _ := in.ReadString('\n')

	// 统计目标字符的出现次数
	count := make(map[byte]int)
	for i := 0; i < len(s); i++ {
		count[s[i]]++
	}

	// 按 "String" 顺序输出
	order := []byte{'S', 't', 'r', 'i', 'n', 'g'}
	total := 0
	for _, c := range order {
		total += count[c]
	}

	// 循环按顺序输出，每轮输出 "String" 中各字符一次（若还有剩余）
	for total > 0 {
		for _, c := range order {
			if count[c] > 0 {
				out.WriteByte(c)
				count[c]--
				total--
			}
		}
	}
	out.WriteByte('\n')
}
```

### 代码流程图

```mermaid
flowchart TD
    A["开始"] --> B["读取输入字符串 s"]
    B --> C["统计各字符出现次数"]
    C --> D["定义输出顺序 order"]
    D --> E["计算目标字符总数 total"]
    E --> F{"total > 0"}
    F -- "是" --> G{"遍历 order 中每个字符"}
    G -- "是" --> H{"count[c] > 0"}
    H -- "是" --> I["输出字符 c，递减计数"]
    I --> G
    H -- "否" --> G
    G -- "否" --> F
    F -- "否" --> J["输出换行"]
    J --> K["结束"]
```

### 解题流程图

```mermaid
flowchart TD
    A["开始"] --> B["输入字符串"]
    B --> C["统计 S t r i n g 出现次数"]
    C --> D["计算总字符数"]
    D --> E{"还有字符未输出"}
    E -- "是" --> F["按 String 顺序输出各字符一次"]
    F --> E
    E -- "否" --> G["结束"]
```
