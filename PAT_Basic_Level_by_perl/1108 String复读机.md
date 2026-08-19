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

- 按 `S t r i n g` 顺序循环输出，忽略字符串中不属于这 6 个字符的字母。
- 统计输入中 S/t/r/i/n/g 各字符的出现次数存入 `%cnt`。
- 循环：每次按顺序遍历 `@order = (S,t,r,i,n,g)`，若某字符 `cnt > 0` 则输出并 `cnt--`，`total--`。
- 直到 `total == 0` 停止。
- 时间复杂度 O(L + 输出长度)，空间复杂度 O(1)。

### 算法分析

**算法类型**
计数 + 按固定顺序循环输出

**时间复杂度**
O(L + 输出长度)，L 为输入长度

**空间复杂度**
O(1)，仅 6 个计数器

**核心思想**
统计 6 个目标字符频次，按 `String` 顺序循环取一个输出直到耗尽

**边界情况**
输出保证非空；输入可能包含大写 S 和小写 t/r/i/n/g（区分大小写）；其他字符全部忽略

---

### 代码流程说明

1. 读入整行字符串。
2. 统计 `S,t,r,i,n,g` 六字符出现次数。
3. 循环：按 `@order` 顺序遍历，`cnt>0` 则输出该字符并 `cnt--,total--`。
4. `total==0` 时结束输出。

### 代码实现

```perl
use strict;
use warnings;
use utf8;
binmode(STDIN,  ':encoding(UTF-8)');
binmode(STDOUT, ':encoding(UTF-8)');

# 1108 String复读机 — 按 String 顺序循环输出
my $s = "";
while (my $line = <STDIN>) { $s .= $line; }
chomp $s;
$s =~ s/\r//g;
$s =~ s/\n//g;
my @order = ('S','t','r','i','n','g');
my %cnt;
$cnt{$_}=0 for @order;
for my $ch (split //, $s) { $cnt{$ch}++ if exists $cnt{$ch}; }
my $total = 0; $total += $cnt{$_} for @order;
my $out = "";
while ($total > 0) {
    for my $c (@order) {
        if ($cnt{$c} > 0) { $out .= $c; $cnt{$c}--; $total--; }
    }
}
print "$out\n";
```

### 代码流程图

```mermaid
flowchart TD
    A["开始"] --> B["读入字符串 s"]
    B --> C["统计 S,t,r,i,n,g 的计数"]
    C --> D["total = sum(cnt)"]
    D --> E{"total > 0?"}
    E -- "是" --> F["遍历 @order"]
    F --> G{"cnt[c] > 0?"}
    G -- "是" --> H["输出 c cnt-- total--"]
    G -- "否" --> F
    H --> E
    E -- "否" --> I["输出换行"]
    I --> J["结束"]
```

### 解题流程图

```mermaid
flowchart TD
    A["开始"] --> B["读入字符串"]
    B --> C["统计 6 个目标字符频次"]
    C --> D["按 String 顺序循环取字符输出"]
    D --> E["耗尽所有目标字符"]
    E --> F["结束"]
```
