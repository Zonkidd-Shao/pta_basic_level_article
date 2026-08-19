# 1043 输出PATest

---

### 题目描述

给定一个长度不超过 $10^4$ 的、仅由英文字母构成的字符串。请将字符重新调整顺序，按 `PATestPATest....` 这样的顺序输出，并忽略其它字符。当然，六种字符的个数不一定是一样多的，若某种字符已经输出完，则余下的字符仍按 PATest 的顺序打印，直到所有字符都被输出。

### 输入格式：

输入在一行中给出一个长度不超过 $10^4$ 的、仅由英文字母构成的非空字符串。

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

- 统计各目标字符频次
- 按P、A、T、e、s、t的固定顺序循环取出尚有剩余的字符
- 直到所有字符都输出完毕

### 代码流程说明

1. 读取输入字符串
2. 统计P、A、T、e、s、t六个字符的出现次数
3. 按P、A、T、e、s、t的顺序循环输出
4. 每轮循环中，如果某字符还有剩余则输出
5. 直到所有字符都输出完毕

### 代码实现

```go
/*
题目：1043 输出PATest
实现原理：统计各目标字符频次，按 P、A、T、e、s、t 的固定顺序循环取出尚有剩余的字符。
*/
package main

import (
	"bufio"
	"fmt"
	"os"
	"strings"
)

// 输出PATest：按 P A T e s t 顺序循环输出字母，直到耗尽。
func main() {
	scanner := bufio.NewScanner(os.Stdin)
	if !scanner.Scan() {
		return
	}
	s := strings.TrimSpace(scanner.Text())
	cnt := make(map[rune]int)
	for _, c := range s {
		cnt[c]++
	}
	order := []rune{'P', 'A', 'T', 'e', 's', 't'}
	var b strings.Builder
	for {
		empty := true
		for _, c := range order {
			if cnt[c] > 0 {
				b.WriteRune(c)
				cnt[c]--
				empty = false
			}
		}
		if empty {
			break
		}
	}
	fmt.Println(b.String())
}
```

### 代码流程图

```mermaid
flowchart TD
    A["开始"] --> B["读取字符串"]
    B --> C["统计P、A、T、e、s、t的频次"]
    C --> D["按顺序循环输出"]
    D --> E{"还有字符剩余?"}
    E -- "是" --> F["输出当前字符"]
    F --> D
    E -- "否" --> G["结束"]
```

### 解题流程图

```mermaid
flowchart TD
    A["开始"] --> B["读取输入"]
    B --> C["统计目标字符频次"]
    C --> D["按PATest顺序循环输出"]
    D --> E["直到所有字符输出"]
    E --> F["结束"]
```
