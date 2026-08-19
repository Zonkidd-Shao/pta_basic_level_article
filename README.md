# PAT Basic Level 文章版 / PAT 乙级博客文章库

> 浙江大学 PAT（Programming Ability Test）乙级 1001–1125 共 125 题的**博客文章化**题解仓库。基于 [`PAT_Basic_Level` 代码仓库](https://github.com/Zonkidd-Shao/pta_basic_level_practice) 二次加工，每题按语言生成一篇可直接发布的完整 Markdown 文章，覆盖 C / C++ / Go / Java / Lua / Perl / 仓颉（Cangjie）7 种语言，共 875 篇。

[![PAT](https://img.shields.io/badge/PAT-Basic%20Level-015793)](https://pintia.cn/problem-sets/994805260223102976/exam/overview)
[![Articles](https://img.shields.io/badge/Articles-875%20(125×7)-brightgreen)](#目录结构)
[![Languages](https://img.shields.io/badge/Languages-7-blue)](#多语言覆盖)
[![Format](https://img.shields.io/badge/Format-Blog%20Ready-orange)](#文章结构)
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](#许可)

---

## 项目简介

本仓库是 [PAT_Basic_Level](../PAT_Basic_Level) **代码仓库**的衍生——**文章仓库**，定位为「一题一文、开箱即发」的博客/专栏数据源。

- **题量完整**：收录 `1001` 至 `1125` 全部 125 题，编号连续，无遗漏。
- **一题一文**：同一道题按语言各生成一篇独立文章（`1001 害死人不偿命的(3n+1)猜想.md`），标题、题干、思路、代码、流程图一体化，适配 CSDN / 掘金 / 知乎 / Hexo / Hugo 等平台直接发布。
- **多语言对照**：提供 7 种语言版本（`by_c` / `by_cpp` / `by_go` / `by_java` / `by_lua` / `by_perl` / `by_cjc`），便于对比学习与多平台分发。
- **图解辅助**：每篇均含 **代码流程图** + **解题流程图**（Mermaid `flowchart`），在 GitHub / Typora / Obsidian 中可直接渲染。
- **模板驱动**：根目录提供 `编程题模板.md` / `函数题模板.md`，保证全库文章结构统一，便于脚本批量生成与校验。

> 远程仓库：`git@github.com:Zonkidd-Shao/pta_basic_level_article.git`
> 上游代码仓库：`git@github.com:Zonkidd-Shao/pta_basic_level_practice.git`（即 `PAT_Basic_Level/`）

---

## 与代码仓库的区别

| 维度 | `PAT_Basic_Level`（代码仓库） | `PAT_Basic_Level文章`（本仓库） |
|------|-------------------------------|----------------------------------|
| 定位 | 可提交源码 + 题干存档 | 可发布博客文章 |
| 目录形态 | `PAT_Basic_Level_by_c/1001 题名/1001 题名.c + .md + 题目详解.md`（二级目录） | `PAT_Basic_Level_by_c/1001 题名.md`（扁平文件，一题一文件） |
| 语言数 | 11（C/C++/Py3/Java/Go/Lua/Perl/Ruby/R/Cangjie/Markdown） | 7（C/C++/Go/Java/Lua/Perl/Cangjie） |
| 文件总数 | 约 2700+（源码 + 题干 + 详解） | 875 篇文章 + 2 模板 = 877 文件 |
| 单篇内容 | 源码与题干分离，`题目详解.md` 仅 C 有 | 题干 + 思路 + 算法分析 + 代码实现 + 双流程图 合一 |
| 适用场景 | 本地编译、判题提交、离线题库 | 博客发布、专栏连载、PDF/电子书生成 |

---

## 目录结构

```
PAT_Basic_Level文章/
├── PAT_Basic_Level_by_c/        # C 语言文章 125 篇（.md，含 C 代码块）
├── PAT_Basic_Level_by_cpp/      # C++ 文章 125 篇
├── PAT_Basic_Level_by_go/       # Go 文章 125 篇
├── PAT_Basic_Level_by_java/     # Java 文章 125 篇
├── PAT_Basic_Level_by_lua/      # Lua 文章 125 篇
├── PAT_Basic_Level_by_perl/     # Perl 文章 125 篇
├── PAT_Basic_Level_by_cjc/      # 仓颉 Cangjie 文章 125 篇
├── 编程题模板.md                # 编程题文章模板（9 节）
├── 函数题模板.md                # 函数题文章模板（预留）
└── README.md
```

> 扁平化设计：`PAT_Basic_Level_by_c/1001 害死人不偿命的(3n+1)猜想.md` 即为一篇完整文章，无需进入子目录；利于 `glob` 批量处理与静态站点生成。

统计：`7 语言 × 125 题 = 875 篇`，`875 + 2 模板 = 877 文件`。

---

## 多语言覆盖

| 目录 | 语言 | 文章数 | 代码块语言标记 | 备注 |
|------|------|--------|---------------|------|
| `PAT_Basic_Level_by_c` | C (C11) | 125 | `c` | 注释最详，`printf/scanf` |
| `PAT_Basic_Level_by_cpp` | C++ (C++17) | 125 | `cpp` | `cin/cout`，STL 写法 |
| `PAT_Basic_Level_by_go` | Go | 125 | `go` | `bufio` / `fmt` |
| `PAT_Basic_Level_by_java` | Java | 125 | `java` | `BufferedReader` / `Scanner`，含 `Main` 类 |
| `PAT_Basic_Level_by_lua` | Lua | 125 | `lua` | Lua 5.x |
| `PAT_Basic_Level_by_perl` | Perl | 125 | `perl` | `strict`/`warnings` |
| `PAT_Basic_Level_by_cjc` | 仓颉 Cangjie | 125 | `cjc` | 华为仓颉 `cjc` 工具链 |

---

## 文章结构

每篇 Markdown 遵循 `编程题模板.md:1-19` 定义的 9 节结构（`函数题模板.md:1-19` 预留函数题扩展）：

```markdown
# 1001 害死人不偿命的(3n+1)猜想

### 题目描述
### 输入格式：
### 输出格式：
### 输入样例：
### 输出样例：
### 解题思路          # 要点列表，含数据组织与核心判断
### 算法分析          # 算法类型 / 时间复杂度 / 空间复杂度 / 边界情况
### 代码流程说明      # 分步骤对应源码行
### 代码实现          # 完整可提交源码块（带文件头注释）
### 代码流程图        # Mermaid flowchart，与代码一一对应
### 解题流程图        # Mermaid flowchart，抽象解题逻辑
```

> 部分早期文章（如 `PAT_Basic_Level_by_lua/*`、`PAT_Basic_Level_by_cjc/*`）在文首额外保留 `**时间限制** / **内存限制**` 元信息；其余语言以纯题干为主，格式完全兼容。

示例摘自 `PAT_Basic_Level_by_c/1001 害死人不偿命的(3n+1)猜想.md:60-131`：

````markdown
### 解题思路
- 本题直接模拟卡拉兹（Collatz）猜想的迭代过程……
- 数据组织非常简单，只需一个整型变量 n……
- 核心判断条件为 `n != 1`……

### 代码实现
```c
#include <stdio.h>
int main() {
    int n, count = 0;
    scanf("%d", &n);
    while (n != 1) {
        if (n % 2 == 0) n /= 2;
        else n = (3 * n + 1) / 2;
        count++;
    }
    printf("%d\n", count);
    return 0;
}
```

### 代码流程图
```mermaid
flowchart TD
    A["开始"] --> B["读入正整数 n，count 初始化为 0"]
    B --> C{"n 是否等于 1?"}
    C -- 否 --> D{"n 是否为偶数?"}
    ...
```
````

---

## 题目列表

> 1001–1125 共 125 题，编号连续。每个语言目录下均可按题号直接检索。

<details>
<summary>展开查看完整题单（125 题）</summary>

| 题号 | 题名 | 题号 | 题名 | 题号 | 题名 |
|------|------|------|------|------|------|
| 1001 | 害死人不偿命的(3n+1)猜想 | 1002 | 写出这个数 | 1003 | 我要通过！ |
| 1004 | 成绩排名 | 1005 | 继续(3n+1)猜想 | 1006 | 换个格式输出整数 |
| 1007 | 素数对猜想 | 1008 | 数组元素循环右移问题 | 1009 | 说反话 |
| 1010 | 一元多项式求导 | 1011 | A+B 和 C | 1012 | 数字分类 |
| 1013 | 数素数 | 1014 | 福尔摩斯的约会 | 1015 | 德才论 |
| 1016 | 部分A+B | 1017 | A除以B | 1018 | 锤子剪刀布 |
| 1019 | 数字黑洞 | 1020 | 月饼 | 1021 | 个位数统计 |
| 1022 | D进制的A+B | 1023 | 组个最小数 | 1024 | 科学计数法 |
| 1025 | 反转链表 | 1026 | 程序运行时间 | 1027 | 打印沙漏 |
| 1028 | 人口普查 | 1029 | 旧键盘 | 1030 | 完美数列 |
| 1031 | 查验身份证 | 1032 | 挖掘机技术哪家强 | 1033 | 旧键盘打字 |
| 1034 | 有理数四则运算 | 1035 | 插入与归并 | 1036 | 跟奥巴马一起编程 |
| 1037 | 在霍格沃茨找零钱 | 1038 | 统计同成绩学生 | 1039 | 到底买不买 |
| 1040 | 有几个PAT | 1041 | 考试座位号 | 1042 | 字符统计 |
| 1043 | 输出PATest | 1044 | 火星数字 | 1045 | 快速排序 |
| 1046 | 划拳 | 1047 | 编程团体赛 | 1048 | 数字加密 |
| 1049 | 数列的片段和 | 1050 | 螺旋矩阵 | 1051 | 复数乘法 |
| 1052 | 卖个萌 | 1053 | 住房空置率 | 1054 | 求平均值 |
| 1055 | 集体照 | 1056 | 组合数的和 | 1057 | 数零壹 |
| 1058 | 选择题 | 1059 | C语言竞赛 | 1060 | 爱丁顿数 |
| 1061 | 判断题 | 1062 | 最简分数 | 1063 | 计算谱半径 |
| 1064 | 朋友数 | 1065 | 单身狗 | 1066 | 图像过滤 |
| 1067 | 试密码 | 1068 | 万绿丛中一点红 | 1069 | 微博转发抽奖 |
| 1070 | 结绳 | 1071 | 小赌怡情 | 1072 | 开学寄语 |
| 1073 | 多选题常见计分法 | 1074 | 宇宙无敌加法器 | 1075 | 链表元素分类 |
| 1076 | Wifi密码 | 1077 | 互评成绩计算 | 1078 | 字符串压缩与解压 |
| 1079 | 延迟的回文数 | 1080 | MOOC期终成绩 | 1081 | 检查密码 |
| 1082 | 射击比赛 | 1083 | 是否存在相等的差 | 1084 | 外观数列 |
| 1085 | PAT单位排行 | 1086 | 就不告诉你 | 1087 | 有多少不同的值 |
| 1088 | 三人行 | 1089 | 狼人杀-简单版 | 1090 | 危险品装箱 |
| 1091 | N-自守数 | 1092 | 最好吃的月饼 | 1093 | 字符串A+B |
| 1094 | 谷歌的招聘 | 1095 | 解码PAT准考证 | 1096 | 大美数 |
| 1097 | 矩阵行平移 | 1098 | 岩洞施工 | 1099 | 性感素数 |
| 1100 | 校庆 | 1101 | 兔子跳 | 1102 | 教超冠军卷 |
| 1103 | 缘分数 | 1104 | 天长地久 | 1105 | 链表合并 |
| 1106 | 2019数列 | 1107 | 老鼠爱大米 | 1108 | String复读机 |
| 1109 | 擅长C | 1110 | 区块反转 | 1111 | 对称日 |
| 1112 | 超标区间 | 1113 | 钱串子的加法 | 1114 | 全素日 |
| 1115 | 裁判机 | 1116 | 新生舞会 | 1117 | 艾丁顿数（升级版） |
| 1118 | 围观人数 | 1119 | 胖达与盆盆奶 | 1120 | 买地攻略 |
| 1121 | 子串变位 | 1122 | 超能力者 | 1123 | 舍入 |
| 1124 | 最近的斐波那契数 | 1125 | 链表排序 |  |  |

</details>

---

## 快速开始

### 克隆仓库

```bash
git clone git@github.com:Zonkidd-Shao/pta_basic_level_article.git
cd pta_basic_level_article   # 即 PAT_Basic_Level文章
```

### 本地预览与发布

```bash
# 查看单篇（以 C 语言 1001 为例）
cat "PAT_Basic_Level_by_c/1001 害死人不偿命的(3n+1)猜想.md"

# 统计各语言篇数
for d in PAT_Basic_Level_by_*/; do echo "$d: $(ls -1 "$d" | wc -l) 篇"; done
# => PAT_Basic_Level_by_c: 125 篇 ...

# 全库文章总数
ls PAT_Basic_Level_by_*/*.md | wc -l
# => 875

# 校验文章结构（是否均含 9 节）
grep -L "解题流程图" PAT_Basic_Level_by_c/*.md || echo "全部包含"

# 批量提取代码块用于判题验证（示例：提取 C 代码块）
awk '/```c/{flag=1;next}/```/{flag=0}flag' "PAT_Basic_Level_by_c/1001 害死人不偿命的(3n+1)猜想.md" > /tmp/1001.c
gcc /tmp/1001.c -o /tmp/a.out && echo 3 | /tmp/a.out  # => 5

# 用 pandoc 合并为 PDF（需安装 pandoc + mermaid-filter）
# pandoc PAT_Basic_Level_by_c/*.md -o PAT_Basic_C.pdf
```

> 文件名含空格与中文，脚本中务必加引号：`cat "PAT_Basic_Level_by_c/1001 害死人不偿命的(3n+1)猜想.md"`，或使用 `find . -name "*.md" -print0 | xargs -0`。

### 关联代码仓库

文章中的 `代码实现` 块与 `PAT_Basic_Level` 代码仓库的源码一一对应，可直接复制到 [PTA 提交页](https://pintia.cn/problem-sets/994805260223102976/problems/type/7) 选择对应编译器提交。

---

## 写作规范

- **模板约束**：新增文章必须基于 `编程题模板.md:1-13`（编程题）或 `函数题模板.md:1-13`（函数题），保持 9 节顺序不变。
- **代码块**：使用带语言标记的围栏代码块（` ```c` / ` ```cpp` / ` ```java` 等），头部保留题目与思路注释，便于读者复制提交。
- **Mermaid**：每篇必含两张图——`代码流程图`（贴合源码分支）与 `解题流程图`（抽象算法逻辑），节点文案使用中文引号包裹以兼容渲染。
- **命名**：文件名严格为 `{题号} {题名}.md`，与 PTA 官方题名保持一致（含标点与括号）。
- **LaTeX**：题目描述中的数学公式使用 `$$...$$` 行内/块级公式，兼容 Hexo `hexo-renderer-pandoc` 与 GitHub Math。

---

## 贡献指南

欢迎提交 PR / Issue 完善题解或修正笔误：

1. Fork 本仓库并新建分支 `article/10xx-xxx`
2. 遵循 `编程题模板.md` 结构，文件名与现有规范一致
3. 代码块需通过本地样例测试（`echo 样例 | 编译运行`）
4. 提交前执行 `git diff --stat` 确认仅修改预期文件，并检查 Mermaid 是否可渲染

---

## 许可

- 本仓库**文章内容与代码实现**建议采用 **MIT** 许可；
- 题干原文版权归 PTA / 浙江大学所有，仅供学习交流使用；
- 转载发布时请注明出处并保留原文链接。

---

## 致谢

- 浙江大学 PAT 命题组与 PTA 平台
- 上游代码仓库 [pta_basic_level_practice](https://github.com/Zonkidd-Shao/pta_basic_level_practice) 的所有贡献者
- 参与文章化、Mermaid 制图与多语言移植的作者

> 若本仓库对你的博客/专栏有帮助，欢迎 Star ⭐ 支持！
