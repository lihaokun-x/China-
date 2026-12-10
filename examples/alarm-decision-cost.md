---
type: "study-note"
project: "math-science"
data_type: "模拟分层配对质检数据"
---

# 漏报更少，哪套报警规则可以验收？

在同一批缺陷件上，规则 B 比 A 少漏报 9 件。现在把无缺陷件的误报、实际生产缺陷率和人工复检预算加回决策。算完后交付一张验收表，写清候选规则、适用工况和需要暂停的条件。[两套报警规则的配对比较](paired-alarm-comparison.md)

## 给定数据和验收条件

限同一稳定工况。假设开发结束时已锁定 A、B 两套规则及下列门槛，验收样本与开发样本互不重叠。验收按参考检验结果分两层，各层内独立抽件。每件运行 A 和 B。以下都是模拟数据，缺陷件层沿用配对练习的计数。

| 参考检验层 | 两套均报警 | 仅 A 报警 | 仅 B 报警 | 两套均未报警 | 合计 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 缺陷件 | 78 | 2 | 11 | 9 | 100 |
| 无缺陷件 | 30 | 10 | 50 | 910 | 1,000 |

每次报警后复检，耗费 1 点。假定复检能发现报警件的缺陷，每件漏报再计 10 点损失。部署缺陷率另从生产记录估计。本题比较 2% 和 6% 两种情景。若缺陷比例变化，先假定两层内各规则的报警率保持稳定。

- **漏报门槛。** 对两套规则分别计算 97.5% 单侧精确二项上限，要求各自的上限不高于 20%。将两个单侧错误率各设为 2.5%，两条上限同时覆盖各自漏报率的置信水平至少为 95%。这一保证允许同一件上的两次报警相关。
- **预算门槛。** 在给定的部署缺陷率下，每万件预计总成本最多 1,500 点。成本计算使用样本比例作点估计。两项门槛都通过的规则才进入候选，在候选中选择预计成本较低的一套。没有候选时，暂缓更换规则。

先从两层分开算出漏报率和误报率，再算两种生产情景的复检次数、预计成本和验收结果。最后求成本排序的交点，判断此处两套规则能否通过验收。

## 先检查漏报门槛

A 在缺陷件中漏报 $11+9=20$ 件，B 漏报 $2+9=11$ 件。A 在无缺陷件中误报 $30+10=40$ 件，B 误报 $30+50=80$ 件。两种比例使用各自的参考检验层作分母。

| 规则 | 样本漏报率 $m$ | 样本误报率 $f$ | 漏报率单侧上限 | 漏报门槛 |
| --- | ---: | ---: | ---: | --- |
| A | 20/100 = 20% | 40/1,000 = 4% | 29.1843% | 不通过 |
| B | 11/100 = 11% | 80/1,000 = 8% | 18.8301% | 通过 |

设一个规则在 $n$ 个缺陷件中漏报 $x$ 件。在独立同分布的二项模型下，Clopper–Pearson 单侧上限 $u$ 由 $\Pr_{u}(X\leq x)=0.025$ 求得，其中 $X$ 为漏报件数。$x=n$ 时，上限为 1。计算门槛时可直接将 20% 代入左尾。左尾随假设漏报率升高而变小，所以 $\Pr_{0.20}(X\leq x)\leq0.025$ 时，上限不高于 20%。这一步与配对练习的相对差异检验在回答不同的问题。[R 文档中的 Clopper–Pearson 精确区间](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/binom.test.html) · [零事件时的上限](binomial-zero-event-limit.md)

A 的样本漏报率恰好是 20%，但本批证据不足以把 A 的上限压到验收线。

## 用部署缺陷率估计复检和成本

令 $\pi$ 为部署缺陷率。复检比例为 $\pi(1-m)+(1-\pi)f$，每件产品的漏报损失为 $10\pi m$。因此每件的预计成本为

$$
C(\pi)=\pi(1-m)+(1-\pi)f+10\pi m=f+\pi(1+9m-f).
$$

用样本比例代入，得到 $C_A(\pi)=0.04+2.76\pi$，$C_B(\pi)=0.08+1.91\pi$。分层样本的缺陷占比由取样分配决定，部署权重使用题设的 $\pi$。

| 部署缺陷率 | 规则 | 每万件预计复检数 | 每万件预计漏报数 | 每万件预计成本 | 两项门槛 |
| --- | --- | ---: | ---: | ---: | --- |
| 2% | A | 552 | 40 | 952 点 | 预算通过，漏报不通过 |
| 2% | B | 962 | 22 | 1,182 点 | 两项通过 |
| 6% | A | 856 | 120 | 2,056 点 | 两项不通过 |
| 6% | B | 1,286 | 66 | 1,946 点 | 漏报通过，预算不通过 |

缺陷率为 2% 时，选 B 进入试用。它预计每万件增加 410 次复检，减少 18 件漏报，净增加 230 点成本，仍符合预算。在 6% 的情景下，两套都超预算，本轮暂缓更换。

令两条成本曲线相等，排序在 $\pi=4/85\approx4.7059\%$ 时改变。对 B 的预算单独求解，$C_B(\pi)\leq0.15$ 相当于 $\pi\leq7/191\approx3.6649\%$。按题设点估计，排序交点出现在 B 已超预算的区间。若最新生产记录只能支持 $\pi$ 在 2% 至 6% 之间，把上端 6% 代入即可看出，预算结论仍需缩小缺陷率范围或降低成本才能通过。

## 变式｜手头样本离两道门槛还有多远？

固定部署缺陷率为 2%，每层样本量和验收门槛也保持原设定。分别改动 B 在一个层内的计数，检查哪一项会触线。

1. **漏报只多一件。** 假设复核发现，原 100 个缺陷件中还少记了 B 的一次漏报。以 20% 代入二项左尾，计数为 11 时概率约 1.2575%，为 12 时约 2.5329%。概率随漏报计数增加，因此 **11 件是最多允许值**。若应记 12 件，观察比例仍只有 12%，但单侧上限已经超过 20%。在误报数仍为 80 时，预计成本为 1,200 点，预算仍通过。
2. **误报最多能增加多少。** 固定 B 在缺陷件中漏报 11 件。在每万件的 200 个缺陷件中，预计复检和漏报损失合计为 $200(1+9\times0.11)=398$ 点。预算剩 1,102 点给 9,800 个无缺陷件，误报率的预算边界是 $1102/9800\approx 11.2449\%$。换回无缺陷验收层的 1,000 件，112 次误报对应 1,495.6 点，可以通过。113 次对应 1,505.4 点，超过预算。原计数是 80 次，所以还有 32 次的点估计余量。

两种变式各自固定另一层的计数。若复核同时改变两个计数，按新数据重算两道门槛。这里的余量也用于提示哪一层的记录更值得先回查，预算一项仍按样本比例作点估计。

## 用 Python 复算

代码用浮点二分显示精确二项上限。通过判断用分数计算 20% 门槛处的尾概率，预算与边界也用精确分数，避免把四舍五入后的数字当作判定依据。

```python
from fractions import Fraction
from math import comb


miss_pairs = (9, 11, 2, 78)  # 缺陷件的双漏、仅 A 漏、仅 B 漏、均报警
false_pairs = (30, 10, 50, 910)  # 无缺陷件的双报、仅 A 报、仅 B 报、均未报警
miss_count = [miss_pairs[0] + miss_pairs[i] for i in (1, 2)]
false_count = [false_pairs[0] + false_pairs[i] for i in (1, 2)]
miss_rates = [Fraction(x, sum(miss_pairs)) for x in miss_count]
false_rates = [Fraction(x, sum(false_pairs)) for x in false_count]
miss_cap = Fraction(1, 5)
budget = 1_500
miss_cost = 10
batch_size = 10_000


def lower_tail(x, n, p):
    return sum(comb(n, k) * p ** k * (1 - p) ** (n - k) for k in range(x + 1))


def upper_limit(x, n):
    if x == n:
        return 1.0
    left, right = 0.0, 1.0
    for _ in range(60):
        middle = (left + right) / 2
        if lower_tail(x, n, middle) > 0.025:
            left = middle
        else:
            right = middle
    return right


eligible = [lower_tail(x, sum(miss_pairs), miss_cap) <= Fraction(1, 40) for x in miss_count]
for name, x, passes in zip("AB", miss_count, eligible):
    limit = upper_limit(x, sum(miss_pairs))
    status = "通过" if passes else "不通过"
    print(f"{name} 漏报上限 {limit:.4%}，{status}")

intercepts = false_rates
slopes = [1 + (miss_cost - 1) * m - f for m, f in zip(miss_rates, false_rates)]
for prevalence in (Fraction(2, 100), Fraction(6, 100)):
    costs = [batch_size * (a + b * prevalence) for a, b in zip(intercepts, slopes)]
    qualified = {
        name: cost for name, cost, passes in zip("AB", costs, eligible)
        if passes and cost <= budget
    }
    recommendation = "暂停"
    if qualified:
        lowest_cost = min(qualified.values())
        recommendation = "、".join(name for name, cost in qualified.items() if cost == lowest_cost)
    print(f"缺陷率 {float(prevalence):.0%}，A {costs[0]} 点，B {costs[1]} 点，{recommendation}")

tie = (intercepts[1] - intercepts[0]) / (slopes[0] - slopes[1])
budget_edge = (Fraction(budget, batch_size) - intercepts[1]) / slopes[1]
print(f"成本排序交点 {tie}，约 {float(tie):.4%}")
print(f"B 的预算边界 {budget_edge}，约 {float(budget_edge):.4%}")

observed_misses = miss_count[1]
for x in (observed_misses, observed_misses + 1):
    tail = lower_tail(x, sum(miss_pairs), miss_cap)
    print(f"B 漏报 {x} 件，门槛处左尾 {float(tail):.4%}")

deployed_defects = batch_size * Fraction(2, 100)
deployed_normal = batch_size - deployed_defects
defect_cost = deployed_defects * (1 + (miss_cost - 1) * miss_rates[1])
normal_sample = sum(false_pairs)
false_alarm_cap = (budget - defect_cost) * normal_sample // deployed_normal
for x in (false_alarm_cap, false_alarm_cap + 1):
    cost = defect_cost + deployed_normal * Fraction(x, normal_sample)
    print(f"B 误报 {x} 件，预计成本 {float(cost):.1f} 点")
```

```text
A 漏报上限 29.1843%，不通过
B 漏报上限 18.8301%，通过
缺陷率 2%，A 952 点，B 1182 点，B
缺陷率 6%，A 2056 点，B 1946 点，暂停
成本排序交点 4/85，约 4.7059%
B 的预算边界 7/191，约 3.6649%
B 漏报 11 件，门槛处左尾 1.2575%
B 漏报 12 件，门槛处左尾 2.5329%
B 误报 112 件，预计成本 1495.6 点
B 误报 113 件，预计成本 1505.4 点
```

试用记录保留分层样本数、参考标签、两规则输出、生产缺陷率取数时段及实际复检代价。漏报的置信上限依赖缺陷件独立和工况稳定，预算列是按三个估计量计算的预计值。若缺陷类型构成、复检能力或同组零件的依赖关系发生变化，先核对模型条件再复算。若据本批调整规则或验收限值，另留新批验收。[独立批次与阈值验收](threshold-holdout-validation.md) · [组内关联的处理](binomial-clustered-zero-event-limit.md) · [理科和数学练习记录](../obsidian/starter-note.md)

下一题让产线占比发生变化，保留相同的总体缺陷率，按线复算漏报门槛和预算。[总体缺陷率同为 2%，为什么要换一套报警规则？](alarm-production-mix.md)
