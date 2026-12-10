---
type: "study-note"
project: "math-science"
data_type: "模拟分线验收与生产计划数据"
---

# 总体缺陷率同为 2%，为什么要换一套报警规则？

两份生产计划的总体缺陷率相同，甲、乙线的产量占比不同。本题先按线判断漏报门槛，再按生产计划估算每万件的复检和漏报成本。练习完成后，应能解释验收样本的比例如何换算成投产预测。[漏报和预算的两道门槛](alarm-decision-cost.md)

## 题目与条件

验收前锁定 A、B 两套规则。每条线分别从缺陷件和无缺陷件中独立抽样，各层 1,000 件。参考标签由独立检验给出。同一件同时运行两套规则。下表只列本题会用到的模拟计数。

| 产线 | 缺陷件数 | A 漏报 | B 漏报 | 无缺陷件数 | A 误报 | B 误报 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 甲 | 1,000 | 170 | 60 | 1,000 | 40 | 20 |
| 乙 | 1,000 | 170 | 160 | 1,000 | 40 | 140 |

两条线都要使用同一套规则。每次报警触发一次复检，计 1 点。每次漏报另计 10 点。复检能发现报警件中的缺陷。两条线生产时的缺陷率均为 2%，各线内的漏报率与误报率沿用验收估计。生产计划一的甲、乙线产量为 9,000、1,000 件，计划二为 1,000、9,000 件。

1. **漏报门槛。** 用四个「规则 × 产线」的单侧精确上限验收，四个上限的联合覆盖率至少为 95%。一套规则的两条线上限都须不高于 20%。
2. **预算门槛。** 每万件预计成本最多 1,500 点。在满足两项门槛的规则中选预计成本最低的一套。

先写出两份计划的缺陷件数，再按线预测复检与漏报。用合并验收样本的比例再算一次，看选择是否会变。

## 先按线检查漏报

给四个上限各分配 $0.05/4=0.0125$ 的单侧错误率，联合覆盖至少为 95%。同一件的 A、B 结果可以相关。对每条线的某一规则，按固定漏报率下的独立二项模型，在 $p=0.20$ 代入已观察的漏报数 $x$。精确左尾 $\Pr_{0.20}(X\leq x)$ 不高于 0.0125 时，对应上限即不高于 20%。[精确上限的验收计算](alarm-decision-cost.md#先检查漏报门槛)

| 规则 | 甲线漏报数与左尾 | 乙线漏报数与左尾 | 两线均过漏报门槛 |
| --- | --- | --- | --- |
| A | 170，约 0.00888892 | 170，约 0.00888892 | 是 |
| B | 60，约 $2.44783\times 10^{-36}$ | 160，约 0.00068803 | 是 |

## 用产量和各线缺陷率计算成本

对产线 $j$，设产量为 $N_j$，缺陷率为 $\pi_j$，该规则在缺陷件中的漏报率为 $m_j$，在无缺陷件中的误报率为 $f_j$。先估算缺陷件 $D_j=N_j\pi_j$，再计算漏报 $D_jm_j$、复检 $D_j(1-m_j)+(N_j-D_j)f_j$。把各线的复检与十倍漏报相加，得到每万件预计成本。

例如，计划一中 B 在甲线的预计漏报是 $180\times0.06=10.8$ 件。复检包含 $180\times0.94=169.2$ 件缺陷件与 $8{,}820\times0.02=176.4$ 件无缺陷件，共 345.6 件。乙线分别预计漏报 3.2 件、复检 154 件，两线合计成本 $499.6+10\times14=639.6$ 点。小数是期望件数。

| 计划 | 规则 | 每万件预计复检 | 每万件预计漏报 | 每万件预计成本（点） | 预算 |
| --- | --- | ---: | ---: | ---: | --- |
| 一 | A | 558 | 34 | 898 | 通过 |
| 一 | B | 499.6 | 14 | 639.6 | 通过 |
| 二 | A | 558 | 34 | 898 | 通过 |
| 二 | B | 1,424.4 | 30 | 1,724.4 | 超限 |

两份计划各有 200 个预计缺陷件。计划一选 B，计划二选 A。若把 B 的验收计数直接合并，会用 $220/2{,}000=11\%$ 的漏报率和 $160/2{,}000=8\%$ 的误报率，两份计划都得到 1,182 点。这会在计划一误选 A，也会漏判计划二中 B 超预算。验收两层各有一半样本来自乙线，生产计划中乙线的权重分别为 10% 和 90%。

## 复算两个边界

设乙线产量占比为 $w$，两条线的缺陷率仍均为 2%。若全部由甲线生产，B 的每万件预计成本为 504 点。若全部由乙线生产，成本为 1,860 点。因此 B 的成本为 $504+1{,}356w$。A 在两条线的成本均为 898 点。

- **选哪套规则。** 两套规则同价时 $w=197/678\approx29.06\%$。低于该点选 B，高于该点选 A。恰好同价时两套都符合题设。
- **B 何时超预算。** $504+1{,}356w\leq 1{,}500$ 的边界为 $w=83/113\approx73.45\%$。两个边界分别对应成本排序与 B 是否还可验收。边界判断使用未舍入的数。

## 变式｜产量各半，线内缺陷率不同

甲、乙线各生产 5,000 件，缺陷率分别为 1% 和 3%，总体仍为 2%。预计缺陷件分别为 50 和 150 件，无缺陷件为 4,950 和 4,850 件。B 在缺陷件中应按 $50:150$ 加权，在无缺陷件中应按 $4{,}950:4{,}850$ 加权。复算得 B 预计漏报 27 件、复检 951 次、成本 1,221 点。A 的成本仍为 898 点，这份计划选 A。

预算使用验收比例和预计产量计算点估计。上线记录应保留各线的产量、参考检验得出的缺陷率和复检代价。缺陷类型或检验条件改变时，重新核对线内漏报率与误报率。费用改变时，更新成本输入。[理科和数学练习记录](../obsidian/starter-note.md)

## 用 Python 复算

```python
from fractions import Fraction
from math import comb


sample_size = 1_000
rules = ("A", "B")
counts = {
    "甲": {"A": (170, 40), "B": (60, 20)},
    "乙": {"A": (170, 40), "B": (160, 140)},
}
rates = {
    line: {rule: (Fraction(misses, sample_size), Fraction(false_alarms, sample_size))
           for rule, (misses, false_alarms) in results.items()}
    for line, results in counts.items()
}
alpha = Fraction(1, 80)
budget = 1_500


def tail_at_one_fifth(misses):
    numerator = sum(comb(sample_size, k) * 4 ** (sample_size - k)
                    for k in range(misses + 1))
    return Fraction(numerator, 5 ** sample_size)


tails = {(line, rule): tail_at_one_fifth(counts[line][rule][0])
         for line in counts for rule in rules}
eligible = {rule: all(tails[line, rule] <= alpha for line in counts) for rule in rules}
for (line, rule), tail in tails.items():
    print(f"{line} {rule} 左尾 {float(tail):.8g}")


def project(rule, plan):
    reviews = misses = 0
    for line, quantity, prevalence in plan:
        defectives = quantity * prevalence
        miss_rate, false_alarm_rate = rates[line][rule]
        missed_on_line = defectives * miss_rate
        misses += missed_on_line
        reviews += defectives - missed_on_line + (quantity - defectives) * false_alarm_rate
    return reviews, misses, reviews + 10 * misses


two_percent = Fraction(2, 100)
plans = {
    "计划一": [("甲", 9_000, two_percent), ("乙", 1_000, two_percent)],
    "计划二": [("甲", 1_000, two_percent), ("乙", 9_000, two_percent)],
    "变式": [("甲", 5_000, Fraction(1, 100)), ("乙", 5_000, Fraction(3, 100))],
}
for name, plan in plans.items():
    cost = {}
    for rule in rules:
        reviews, misses, cost[rule] = project(rule, plan)
        print(f"{name} {rule} 复检 {float(reviews):.1f}，漏报 {float(misses):.1f}，"
              f"成本 {float(cost[rule]):.1f}")
    candidates = [rule for rule in rules if eligible[rule] and cost[rule] <= budget]
    if candidates:
        lowest = min(cost[rule] for rule in candidates)
        print("选择", "、".join(rule for rule in candidates if cost[rule] == lowest))
    else:
        print("暂缓")

a_cost = project("A", [("甲", 10_000, two_percent)])[2]
b_a = project("B", [("甲", 10_000, two_percent)])[2]
b_b = project("B", [("乙", 10_000, two_percent)])[2]
print("同价边界", (a_cost - b_a) / (b_b - b_a))
print("B 的预算边界", (budget - b_a) / (b_b - b_a))
```

```text
甲 A 左尾 0.0088889207
甲 B 左尾 2.4478282e-36
乙 A 左尾 0.0088889207
乙 B 左尾 0.00068803341
计划一 A 复检 558.0，漏报 34.0，成本 898.0
计划一 B 复检 499.6，漏报 14.0，成本 639.6
选择 B
计划二 A 复检 558.0，漏报 34.0，成本 898.0
计划二 B 复检 1424.4，漏报 30.0，成本 1724.4
选择 A
变式 A 复检 558.0，漏报 34.0，成本 898.0
变式 B 复检 951.0，漏报 27.0，成本 1221.0
选择 A
同价边界 197/678
B 的预算边界 83/113
```
