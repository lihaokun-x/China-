---
type: "study-note"
project: "math-science"
data_type: "模拟配对质检数据"
---

# 同一批缺陷件，怎样比较两套报警规则？

一条规则漏报 20 件，另一条漏报 11 件。同一批零件都交给两条规则时，要回到逐件记录，看哪条规则漏掉了哪些零件。本题用配对四格表比较漏报率，并给出两个边际计数相同、检验结果不同的例子。[独立批次与阈值验收](threshold-holdout-validation.md)

## 题目

在稳定工况下独立抽取 100 个缺陷件。参考检验独立于两规则的输出，确认这 100 件均有缺陷。开发阶段已固定两套检测算法 A、B，开发样本和本批样本互不重叠。对每件零件保留编号和两条算法的输出，假定不同零件的结果对独立同分布。两套算法使用不同的判别逻辑，所以任一算法都可能单独漏报。

在看结果前，将主要问题写成「B 的漏报率是否低于 A」，单侧显著性水平定为 5%。读表后，计算两规则的漏报率、每百件净少漏报多少件，以及对应的精确 p 值。再求事先将问题写成「两规则的漏报率有无差异」时的双侧 p 值。

| 同一件零件的结果 | B 漏报 | B 报警 | 合计 |
| --- | ---: | ---: | ---: |
| A 漏报 | 9 | 11 | 20 |
| A 报警 | 2 | 78 | 80 |
| 合计 | 11 | 89 | 100 |

## 先算改变量，再检验方向

A 和 B 的样本漏报率分别为 $20/100=20\%$ 和 $11/100=11\%$。从 A 切到 B，11 件从漏报转为报警，2 件从报警转为漏报，净少漏报 $11-2=9$ 件。差值用全部 100 个缺陷件作分母，为 **9 个百分点**。

设 $p_A,p_B$ 是同一目标工况中的漏报概率。设 $\pi_{10}$ 是仅 A 漏报的概率，$\pi_{01}$ 是仅 B 漏报的概率。共同漏报概率同时计入两率，因此 $p_A-p_B=\pi_{10}-\pi_{01}$。若两率相等且有不一致对，这些不一致对的两种方向在模型下等概率。

固定观测到的不一致对总数 $d=11+2=13$。在两率相等的边界上，仅 A 漏报的件数 $X$ 服从 $\mathrm{Binomial}(13,1/2)$。对预先设定的单侧原假设 $p_B\geq p_A$，不一致对朝「仅 A 漏报」方向的概率至多为 $1/2$。因此按等率边界计算 $X\geq11$ 的上尾。件内两条结果可以相关。二项式要求件与件之间独立，并且使用同一抽样机制。

$$
P(X\geq11)=\frac{\binom{13}{11}+\binom{13}{12}+\binom{13}{13}}{2^{13}}
=\frac{92}{8192}\approx0.01123047.
$$

按预设的 5% 水平，拒绝单侧原假设。题设数据支持 B 在该工况的漏报率较低。若事先选择双侧检验，从等率原假设出发，计入同样远离中点的两个尾部 $X\geq11$ 和 $X\leq2$，得到 $0.02246094$。若看到方向后才决定报哪一侧，按双侧口径报告。p 值是原假设下的尾概率，决策时还要记录差值 9 个百分点和事先约定的业务标准。[McNemar 原论文](https://doi.org/10.1007/BF02295996) · [statsmodels 精确检验说明](https://www.statsmodels.org/stable/generated/statsmodels.stats.contingency_tables.mcnemar.html) · [二项分布计算](binomial-miss-rate.md)

## 变式｜边际合计一样，结果会怎样？

保留 A 漏报 20 件、B 漏报 11 件和总数 100，另设两算法共同漏报 0 件。现在仅 A 漏报、仅 B 漏报和均报警分别为 20、11 和 69 件。差值仍为 9 个百分点。检验改用 31 个不一致对，单侧 p 值为 $0.07480639$，双侧为 $0.14961278$。按同一 5% 水平，单侧证据已不足。因此即使知道两条规则的边际计数，也需要逐件配对关系才能复核检验。

若两条规则在本批每一件上的输出都一样，则 $d=0$。精确检验的单侧和双侧 p 值均为 1，本批没有可比较方向的不一致对。若两种不一致方向各 5 对，双侧 p 值为 1，单侧包含平局点，p 值约为 0.62304688。验收时保留两方向的件数，若漏了某规则的一条输出，先登记缺失，检查能否补测及配对缺失是否集中于某一类零件。

## 用 Python 复算

把代码保存为 UTF-8 的 `paired_alarm.py`，运行 `python3 paired_alarm.py`。下方代码先用精确分数算尾概率，再输出四舍五入结果。

```python
from fractions import Fraction
from math import comb


def exact_p_values(only_a, only_b):
    discordant = only_a + only_b
    denominator = 2 ** discordant
    upper = sum(comb(discordant, count) for count in range(only_a, discordant + 1))
    shorter_tail = sum(
        comb(discordant, count) for count in range(min(only_a, only_b) + 1)
    )
    return Fraction(upper, denominator), min(1, Fraction(2 * shorter_tail, denominator))


tables = [
    ("题设", 9, 11, 2, 78),
    ("同边际变式", 0, 20, 11, 69),
    ("不一致对方向平局", 9, 5, 5, 81),
    ("无不一致对", 9, 0, 0, 91),
]
for name, both_miss, only_a, only_b, both_alarm in tables:
    total = both_miss + only_a + only_b + both_alarm
    reduction = Fraction(100 * (only_a - only_b), total)
    one_sided, two_sided = exact_p_values(only_a, only_b)
    print(f"{name} 不一致对={only_a + only_b} 差={float(reduction):.1f}个百分点 "
          f"单侧={float(one_sided):.8f} 双侧={float(two_sided):.8f}")
```

```text
题设 不一致对=13 差=9.0个百分点 单侧=0.01123047 双侧=0.02246094
同边际变式 不一致对=31 差=9.0个百分点 单侧=0.07480639 双侧=0.14961278
不一致对方向平局 不一致对=10 差=0.0个百分点 单侧=0.62304688 双侧=1.00000000
无不一致对 不一致对=0 差=0.0个百分点 单侧=1.00000000 双侧=1.00000000
```

把准备上线的判断写在另一栏。本题只抽缺陷件，比较的是漏报。要估计误报，需要对参考检验确认为无缺陷的件另做配对比较。要判断复检总量或代价，还需记录缺陷率和各类错误的代价。若若干零件共用批次或设备状态，也要核查独立单位是否应按组定义。[独立批次与阈值验收](threshold-holdout-validation.md) · [分组零漏报](binomial-clustered-zero-event-limit.md) · [理科和数学练习记录](../obsidian/starter-note.md)

下一题补上一组无缺陷件，分别核对漏报上限和预算，再看生产缺陷率变化后验收会不会改变。[报警规则的验收决策](alarm-decision-cost.md)
