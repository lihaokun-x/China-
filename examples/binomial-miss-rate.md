---
type: "study-note"
project: "math-science"
data_type: "模拟质检数据"
---

# 同样漏报 27%，证据有多强？

上一题的规则 B 在 200 个缺陷件中漏报 54 件。本批最多允许漏报 $200\times25\%=50$ 件，所以本批漏报率验收未通过。[两种报警阈值，怎样用独立批次来检验？](threshold-holdout-validation.md)

## 题目｜推断固定工况下的漏报率

固定阈值为 70。假定参考检验准确识别了实际缺陷件，这 200 个缺陷件是同一稳定工况下独立且有代表性的样本，每件漏报的概率同为 $p$。若预先设定单侧显著性水平为 5%，54 次漏报提供了多强的证据支持 $p>25\%$？如果换成在相同条件下抽到 2,000 个缺陷件，其中漏报 540 件呢？

## 解答｜从已观测的次数开始求和

在这些假设下，$n$ 个缺陷件的漏报次数 $X$ 服从二项分布 $\mathrm{Binomial}(n,p)$。原假设是 $p\leq0.25$，备择是 $p>0.25$。在原假设内，$p$ 越大，出现至少 $k$ 次漏报的概率越大，因此用边界 $p=0.25$ 计算单侧 p 值。观察到 $k$ 次漏报时，求和包括恰好 $k$ 次。

$$
P_{p=0.25}(X\geq k)=\sum_{j=k}^{n}\binom{n}{j}(0.25)^j(0.75)^{n-j}
  =\frac{\sum_{j=k}^{n}\binom{n}{j}3^{n-j}}{4^n}.
$$

逐项求和可对照二项分布的概率质量函数。[NIST 二项分布，第 1.3.6.6.18 节](https://www.itl.nist.gov/div898/handbook/eda/section3/eda366i.htm)

| 缺陷件数 $n$ | 漏报件数 $k$ | 观察漏报率 | 单侧 p 值 | 按预先设定的 5% 判断 |
| ---: | ---: | ---: | ---: | --- |
| 200 | 54 | 27% | 0.280765 | 证据不足以拒绝原假设 |
| 2,000 | 540 | 27% | 0.021343 | 拒绝原假设，数据支持漏报率超过 25% |

在边界漏报率 25% 下，200 件里出现至少 54 次漏报的概率约为 28.08%。2,000 件里出现至少 540 次的概率约为 2.13%。观察到的比例相同，样本量改变了它在二项模型下有多罕见。结论适用于题设抽样和固定工况。

## 复算

用 Python 标准库保留整数和精确分数，最后再转成小数显示。

```python
from fractions import Fraction
from math import comb


def upper_tail_at_one_quarter(sample_size, observed_misses):
    numerator = sum(
        comb(sample_size, misses) * 3 ** (sample_size - misses)
        for misses in range(observed_misses, sample_size + 1)
    )
    return Fraction(numerator, 4 ** sample_size)


for sample_size, misses in [(200, 54), (2000, 540)]:
    tail = upper_tail_at_one_quarter(sample_size, misses)
    print(sample_size, misses, f"{float(tail):.6f}")
```

手算可用 2 件作边界检查。在 $p=1/4$ 时，至少漏报 1 件的概率是 $1-(3/4)^2=7/16$。至少漏报 2 件的概率是 $(1/4)^2=1/16$。这两个分数与代码分别代入 $(2,1)$、$(2,2)$ 时的结果相同。

如果还没开始取样，可以按预先设定的误判上限和功效目标来规划。[抽多少缺陷件，才能检出漏报率升高？](binomial-test-design.md)

[理科和数学练习记录](../obsidian/starter-note.md)
