---
type: "study-note"
project: "math-science"
data_type: "模拟质检数据"
---

# 零次漏报，能支持多低的漏报率？

假设用一台新报警仪，按固定阈值检查实际缺陷件。先用参考检验辨认缺陷，入样零件代表所研究的稳定工况，各件的漏报结果独立，漏报概率都为 $p$。设想两次分别事先确定样本量的试验，一次观察 20 个缺陷件，一次观察 60 个。两次都没有发现漏报。

1. 分别计算 $p$ 的单侧 95% 精确置信上限。哪一个结果支持 $p<5\%$？
2. 如果事先规定仅在零漏报且置信上限低于 5% 时判定达标，至少需要计划多少个缺陷件？

## 用零事件的概率反推上限

令 $X$ 为 $n$ 个真实缺陷件中的漏报数。按独立抽样的二项模型，$n$ 件全都触发报警的概率为 $(1-p)^n$，也就是 $P_p(X=0)$。漏报率越高，观测到零漏报的概率越低。单侧 95% 精确上限 $p_U$ 对应左尾概率 $\alpha=0.05$。在本题左尾 $X\leq 0$ 恰好是 $X=0$，所以

$$
(1-p_U)^n=\alpha,\qquad p_U=1-\alpha^{1/n}.
$$

代入两次试验的样本量。表的最后两列分别是用数据推断出的上限，以及在假定 $p=5\%$ 的条件下得到这次零漏报的概率。

| 观测结果 | 单侧 95% 精确上限 | 若 $p=5\%$，零漏报的概率 |
| --- | ---: | ---: |
| 0/20 | 13.9108% | 35.8486% |
| 0/60 | 4.8703% | 4.6070% |

20 件试验的上限高于 5%，证据不足。60 件试验的上限低于 5%，在给定工况和抽样假设下支持 $p<5\%$。这个结论也可用检验复核。若 $p\geq5\%$，零漏报概率至多为 $0.95^n$。在 60 件时它已小于 5%，在 20 件时则超过 5%。[NIST 的置信区间定义](https://www.itl.nist.gov/div898/handbook/prc/section1/prc14.htm) · [NIST TN 2119 §3.4 的单侧上限与检验关系](https://nvlpubs.nist.gov/nistpubs/TechnicalNotes/NIST.TN.2119.pdf#page=22)

置信水平描述抽样方法的长期覆盖。在工况与 $p$ 固定时，反复按同一方案抽样、计算上限，Clopper–Pearson 单侧精确方法在至少 95% 的重复试验中给出覆盖 $p$ 的区间 $[0,p_U]$。如实际出现 $x$ 次漏报且 $x<n$，计算该方法的上限时用观测到的左尾 $P_{p_U}(X\leq x)=0.05$。若 $x=n$，上限为 1。[NIST 单侧精确二项置信限](https://www.itl.nist.gov/div898/software/dataplot/refman2/auxillar/exacbino.htm) · [R `binom.test` 的方法说明](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/binom.test.html)

## 先定样本量

希望在零漏报时得到 $p_U<0.05$，就要使 $(1-0.05)^n<0.05$。对数给出边界 $n>\log(0.05)/\log(0.95)\approx58.40$。用精确分数核对相邻两个整数。

| 缺陷件数 | 在 $p=5\%$ 时零漏报的概率 | 零漏报时是否符合条件 |
| ---: | ---: | --- |
| 58 | 5.1047% | 未达到 |
| 59 | 4.8495% | 达到 |

**至少计划 59 个实际缺陷件。** 整批被筛查的零件总数另行记录。若真实漏报率为 1%，59 件里零漏报的概率为 $0.99^{59}\approx55.27\%$，就是该规则在这一备择值下的功效。沿用零漏报判定时，增加样本量反而会让这个概率降低。若设计还要求达到特定功效，须把这个目标同时纳入对样本量与临界漏报件数的选择。[固定样本量与指定备择值的练习](binomial-test-design.md)

实际复核时先检查抽样单位和样本范围。同一缺陷件连续测 60 次，得到的是该件的重复检测记录。要推断工况下的漏报率，需要代表该工况的缺陷件样本，并核实各件结果的独立性。若同批次可能共享环境或设备误差，需按抽样结构选用合适的模型。

如果 60 件来自 6 个组，先根据组内共同状态确定二项计算的分母，再核对留下的证据能支持怎样的上限。[60 件零漏报，为什么只能按 6 组计算？](binomial-clustered-zero-event-limit.md)

## 用 Python 复算

用 `expm1` 计算 $1-\exp(\log(\alpha)/n)$。用精确分数比较两个概率，避免把四舍五入后的显示值作为通过条件。

```python
from fractions import Fraction
from math import expm1, log

alpha = Fraction(1, 20)
target = Fraction(1, 20)


def upper_limit_after_zero(n):
    return -expm1(log(float(alpha)) / n)


planned_size = 1
while (1 - target) ** planned_size >= alpha:
    planned_size += 1

for n in (20, planned_size - 1, planned_size, 60):
    probability_at_target = (1 - target) ** n
    print(n, f"{upper_limit_after_zero(n):.4%}", f"{float(probability_at_target):.4%}")
print(f"最小计划样本量为 {planned_size}")
```

[理科和数学练习记录](../obsidian/starter-note.md)
