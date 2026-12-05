---
type: "study-note"
project: "math-science"
data_type: "模拟称量数据与仪器条件"
---

# 从零点修正到不确定度预算

上一题用空盘估计零点偏移，得到了 73.35 g 的样品质量估计。这道题沿用同一组模拟读数，计算各项测量不确定度，并检查多称几次能改善哪一项。[秤的重复性与零点修正](balance-repeatability-zero-offset.md)

## 题目与模型

| 对象 | 重复读数（g） |
| --- | --- |
| 空盘 | 0.11，0.12，0.12，0.13，0.12 |
| 样品 | 73.46，73.47，73.48 |

假设每组的短期读数波动独立且工况稳定，两组在采样波动上也独立。题设另给一份独立于这两组读数的模拟仪器资料，在 50–100 g 范围内应用零点修正后，载荷响应仍可能需要一个介于 −0.020 g 和 +0.020 g 的修正量 $d$。本题对这项额外修正采用对称矩形分布，并假设它与两组均值的波动互不相关。所有样品读数共用同一空盘均值和同一载荷修正量。

质量估计的模型是 $\hat m=\bar r_s-\bar r_0+\hat d$。样品均值 $\bar r_s=73.47\,\mathrm g$，空盘均值 $\bar r_0=0.12\,\mathrm g$，矩形分布中心给出 $\hat d=0$。因此质量估计是 73.35 g。求各项标准不确定度、合成结果及取包含因子 $k=2$ 时的扩展不确定度。

## 分清单次散布与均值的不确定度

以样本标准差 $s$ 表示同组读数的散布。若同条件取得 $n$ 个独立读数，均值的标准不确定度估计为 $s/\sqrt n$。样品组三次读数的 $s$ 为 0.01000 g，空盘组五次读数的 $s$ 为 0.00707 g。上述两项采用重复读数做 A 类评定。载荷修正采用模拟仪器资料做 B 类评定。对半宽 $a$ 的对称矩形分布，标准不确定度为 $a/\sqrt 3$。[NIST TN 1297 附录 A.4 和 A.5](https://www.nist.gov/pml/nist-technical-note-1297/nist-tn-1297-appendix-law-propagation-uncertainty) · [NIST TN 1297 §4.6](https://www.nist.gov/pml/nist-technical-note-1297/nist-tn-1297-4-type-b-evaluation-standard-uncertainty)

| 输入量 | 评定依据 | 传播系数 | 标准不确定度（g） |
| --- | --- | ---: | ---: |
| 样品均值 $\bar r_s$ | A 类，$0.01000/\sqrt 3$ | +1 | 0.005774 |
| 空盘均值 $\bar r_0$ | A 类，$\sqrt{0.00005}/\sqrt 5$ | −1 | 0.003162 |
| 载荷修正 $d$ | B 类，$0.020/\sqrt 3$ | +1 | 0.011547 |

先逐件减去空盘均值再平均，得到的也是 $\frac1n\sum_i(r_{s,i}-\bar r_0)=\bar r_s-\bar r_0$。等式右侧的空盘均值只有一项，意味着它的方差整个进入预算一次。逐件修正后的读数共享零点估计，彼此有共同的误差项。载荷修正也是共用的一项。[JCGM VIM 的合成标准不确定度与协方差说明 2.31](https://jcgm.bipm.org/vim/en/2.31.html)

## 合成并报告

按题设，模型的三个输入量互不相关，传播系数的平方都等于 1。把未舍入的标准不确定度平方后相加，再开平方。

$$
u_c(\hat m)=\sqrt{u_s^2+u_0^2+u_d^2}\approx0.013292\,\mathrm g,\qquad
U=2u_c\approx0.026583\,\mathrm g.
$$

按题设选 $k=2$，可报告 **$(73.35\pm0.03)\,\mathrm g$，包含因子 $k=2$**，并保留未舍入的预算。若需给出覆盖概率，应结合合成分布和标准不确定度估计的可靠性来评估。[JCGM VIM 的扩展不确定度 2.35](https://jcgm.bipm.org/vim/en/2.35.html) · [NIST TN 1297 §6](https://www.nist.gov/pml/nist-technical-note-1297/nist-tn-1297-6-expanded-uncertainty)

## 变式｜样品多称九次

假定样品读数增至 12 次，散布仍为 0.01000 g，继续共用原有的空盘估计和载荷修正。样品均值项降至 $0.01000/\sqrt{12}\approx0.002887\,\mathrm g$。空盘均值仍由那五次空盘读数估计。重算得 $u_c\approx0.012315\,\mathrm g$、$U\approx0.024631\,\mathrm g$。如果目标是继续降低这一预算，先找最大分量。这里的载荷项占原合成方差约四分之三，需要额外的载荷响应资料才能进一步评估。

可用毫克独立复核三次称量的预算。三个方差分量分别为 $100/3$、$10$ 和 $400/3$，单位均为 $\mathrm{mg}^2$。相加得 $530/3\,\mathrm{mg}^2$，开平方再换回克，可复得前面的合成结果。

## 用 Python 复算

```python
from math import hypot, sqrt
from statistics import mean, stdev

zero_mg = [110, 120, 120, 130, 120]
sample_mg = [73460, 73470, 73480]
mass_mg = mean(sample_mg) - mean(zero_mg)
u_zero_mg = stdev(zero_mg) / sqrt(len(zero_mg))
u_load_mg = 20 / sqrt(3)
coverage_factor = 2

print(f"修正后质量 {mass_mg / 1000:.2f} g")
for sample_size in (len(sample_mg), 12):
    u_sample_mg = stdev(sample_mg) / sqrt(sample_size)
    combined_mg = hypot(u_sample_mg, u_zero_mg, u_load_mg)
    expanded_mg = coverage_factor * combined_mg
    print(sample_size, f"{combined_mg / 1000:.6f} g", f"{expanded_mg / 1000:.6f} g")
```

接着用公开实测的载荷与挠度数据，按载荷整组留出读数，对比直线和二次校准曲线。[同一载荷测两次，怎样留出校准数据？](pontius-load-cell-calibration.md)

[理科和数学练习记录](../obsidian/starter-note.md)
