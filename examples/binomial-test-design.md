---
type: "study-note"
project: "math-science"
data_type: "模拟质检方案"
---

# 抽多少缺陷件，才能检出漏报率升高？

上一题用已观察的漏报次数计算单侧 p 值。这道题在收集样本前先确定要观察多少个缺陷件，以及漏报多少件时才算证据达到预定要求。[同样漏报 27%，证据有多强？](binomial-miss-rate.md)

## 题目

按固定阈值 70 和同一稳定工况测试。先用参考检验判定实际缺陷件，每个入样缺陷件的报警结果独立，样本能代表这一工况下的缺陷件。令 $p$ 为仪器对缺陷件的漏报概率，研究问题是它是否高于 25%。

- 在 $p\leq0.25$ 时，误判为升高的概率最多为 5%。
- 在 $p=0.30$ 时，判出升高的概率至少为 80%。
- 计划最多观察 600 个实际缺陷件。选用固定样本量，采完以后判定一次。求达到前两项要求的最小样本量 $n$ 和临界漏报次数 $c$。

## 先确定每个样本量的临界次数

设 $X$ 为 $n$ 个缺陷件中的漏报次数，$X\sim\mathrm{Binomial}(n,p)$。规定当 $X\geq c$ 时拒绝原假设 $p\leq0.25$。对固定的 $n$ 和 $c$，$p$ 越大，观察到 $X\geq c$ 的概率越高。因此在原假设边界 $p=0.25$ 检查误判概率即可。选能使右尾概率不超过 0.05 的**最小**整数 $c$，这样在满足误判上限的临界次数中，这个选择给出最高的检出概率。

$$
P_p(X\geq c)=\sum_{j=c}^n\binom{n}{j}p^j(1-p)^{n-j}.
$$

在备择值 $p=0.30$ 下用同一个 $n$ 和 $c$ 计算右尾，所得概率就是该备择值下的功效。用小样本检查临界次数定义。若 $n=2$，在 $p=0.25$ 时两件都漏报的概率为 $1/16$，已经超过 5%。此时记 $c=3$，表示没有达到拒绝条件的观测结果，功效为零。[NIST 二项分布](https://www.itl.nist.gov/div898/handbook/eda/section3/eda366i.htm) · [NIST 关于检验和功效的定义](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35.htm)

## 逐个检查样本量

按 $n=1,2,3,\ldots$ 逐一计算临界次数和功效。表中列出第一个通过的方案、相邻的两个样本量，以及 500 和 501 件时的结果。

| 缺陷件数 $n$ | 临界漏报次数 $c$ | $p=0.25$ 时的拒绝概率 | $p=0.30$ 时的功效 |
| ---: | ---: | ---: | ---: |
| 493 | 140 | 0.046938 | 0.794872 |
| 494 | 140 | 0.049639 | 0.803001 |
| 495 | 141 | 0.042489 | 0.782922 |
| 500 | 142 | 0.045612 | 0.796012 |
| 501 | 142 | 0.048234 | 0.804058 |

**取 494 个缺陷件，观察到至少 140 件漏报时拒绝原假设。** 在原假设边界，临界次数 140 的右尾约为 4.96%，而取 139 次时约为 6.09%，超过了 5% 上限。遍历到 494 前的每个样本量，其最优临界次数下的功效都低于 80%。

从 494 增至 495 件时，临界次数也增至 141，功效暂时下降。精确二项检验中的临界次数只能取整数，因此搜索最小样本量时逐个核查。换一个要检出的变化，所需功效也会变。保持 494 件和 140 次的规则，如果实际漏报率只有 27%，检出率约为 26.60%。[SAS/STAT 关于离散检验功效随样本量变化的算例](https://support.sas.com/documentation/cdl/en/statug/63347/HTML/default/statug_power_a0000001003.htm)

## 用 Python 复算

把 $p=1/4$ 和 $p=3/10$ 写成整数权重，比较分数时保留精确值。输出时再取六位小数。

```python
from fractions import Fraction
from math import comb


def upper_tail(n, cutoff, miss_weight, detected_weight):
    terms = (
        comb(n, k) * miss_weight ** k * detected_weight ** (n - k)
        for k in range(cutoff, n + 1)
    )
    return Fraction(sum(terms), (miss_weight + detected_weight) ** n)


def design_for(n):
    denominator = 4 ** n
    tail_numerator = 0
    cutoff = n + 1
    for k in range(n, -1, -1):
        candidate = tail_numerator + comb(n, k) * 3 ** (n - k)
        if 20 * candidate > denominator:
            break
        tail_numerator = candidate
        cutoff = k
    return cutoff, Fraction(tail_numerator, denominator), upper_tail(n, cutoff, 3, 7)


for n in range(1, 601):
    cutoff, achieved_size, power = design_for(n)
    if power >= Fraction(4, 5):
        print(n, cutoff, f"{float(achieved_size):.6f}", f"{float(power):.6f}")
        print(f"p=0.27 时的功效为 {float(upper_tail(n, cutoff, 27, 73)):.6f}")
        break
else:
    print("搜索上限内没有满足条件的样本量。")
```

采集记录里保留参考检验规则、固定阈值、所需缺陷件数及最终判定规则。记录共筛查了多少零件，以及其中多少个实际缺陷件纳入二项检验。[理科和数学练习记录](../obsidian/starter-note.md)

若问题改为要支持漏报率低于目标，可以从单侧上限着手。[零次漏报，能支持多低的漏报率？](binomial-zero-event-limit.md)
