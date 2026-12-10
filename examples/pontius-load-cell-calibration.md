---
type: "study-note"
project: "math-science"
data_type: "NIST Pontius 公开实测数据子集"
---

# 同一载荷测两次，怎样留出校准数据？

上一题用重复称量估计零点和测量不确定度。这次用公开实测数据判断一条直线是否足以描述载荷与挠度的关系。目标是预测**拟合时没有出现过的载荷档**，所以按载荷值整组留出。[从零点修正到不确定度预算](balance-uncertainty-budget.md)

## 实测数据与留出规则

美国国家标准与技术研究院（NIST）的 Pontius 数据记录了已知载荷 $x$ 与载荷传感器对应的挠度 $y$。NIST 的手册列出两轮按载荷递增的测量，共 20 个载荷、40 行。资料以通用单位描述载荷，本题保留原始数字尺度，误差用原表的挠度单位表示。[NIST StRD 数据说明](https://www.itl.nist.gov/div898/strd/lls/data/Pontius.shtml) · [NIST 手册 §4.6.1.1 的采集过程及数据表](https://www.itl.nist.gov/div898/handbook/pmd/section6/pmd611.htm)

从第一轮的第 1 档起，每隔两档取一档，再取第二轮同载荷的读数。本题用这七档中的第 1、3、5、7 档拟合，第 2、4、6 档检验。两条候选曲线共用这一划分。表中原始记录序号从 ASCII 文件 `Data: y x` 表头下第一条数值记录开始，文件的挠度列在载荷列前。[NIST Pontius ASCII 原始数据](https://www.itl.nist.gov/div898/strd/lls/data/LINKS/DATA/Pontius.dat)

| 原始记录序号 | 载荷 $x$ | 第一轮挠度 | 第二轮挠度 | 用途 |
| --- | ---: | ---: | ---: | --- |
| 1、21 | 150000 | 0.11019 | 0.11052 | 拟合 |
| 4、24 | 600000 | 0.43899 | 0.43886 | 留出 |
| 7、27 | 1050000 | 0.76562 | 0.76596 | 拟合 |
| 10、30 | 1500000 | 1.09146 | 1.09150 | 留出 |
| 13、33 | 1950000 | 1.41599 | 1.41613 | 拟合 |
| 16、36 | 2400000 | 1.73947 | 1.73965 | 留出 |
| 19、39 | 2850000 | 2.06128 | 2.06177 | 拟合 |

先用 **4 档、8 行**求直线和二次式的最小二乘拟合，再用 **3 档、6 行**比较两式的预测。两次挠度读数可以检验同档读数的散布。两条都留出，才构成该档载荷的留出检验。

## 由拟合档求校准曲线

把载荷换成 $z=(x-1500000)/450000$。七档依次对应 $z=-3,-2,-1,0,1,2,3$。四个拟合档的平均挠度 $\bar y_i$ 依次为 0.110355、0.765790、1.416060、2.061525。每档有两条读数。把每条读数的残差平方相加，可以拆成组内离差平方和与两倍的档均值残差平方和。前一项与曲线的系数无关，因此用四个档均值等权拟合会得到与直接拟合八行相同的系数。

拟合档的 $z_i$ 与 $z_i^2-5$ 的平均值均为零，两列乘积之和也为零。设直线为 $\hat y=a+bz$，二次式为 $\hat y=a+bz+c(z^2-5)$，最小二乘系数可以分别计算。

$$
a=\frac{1}{4}\sum_i\bar y_i=1.0884325,qquad
b=\frac{\sum_i z_i\bar y_i}{20}=0.325189,qquad
c=\frac{\sum_i(z_i^2-5)\bar y_i}{64}=-0.000623125.
$$

直线使用 $a$ 和 $b$。将二次式整理为 $\hat y=1.091548125+0.325189z-0.000623125z^2$。这些小数位留给复算，读数精度仍由原始数据决定。

## 到没见过的载荷档检查预测

记留出档的有符号残差为该档平均挠度减去预测值。正残差表示曲线低估了档均值。算出三档后，取三个绝对值的平均，衡量两条曲线预测同档平均挠度的表现。

| 留出载荷 | 档均值 | 直线预测 | 直线残差 | 二次式预测 | 二次式残差 |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 600000 | 0.438925 | 0.438054500 | +0.000870500 | 0.438677625 | +0.000247375 |
| 1500000 | 1.091480 | 1.088432500 | +0.003047500 | 1.091548125 | −0.000068125 |
| 2400000 | 1.739560 | 1.738810500 | +0.000749500 | 1.739433625 | +0.000126375 |

以 **3 档** 为分母，平均绝对误差由直线的 **0.001555833** 降至二次式的 **0.000147292**。若关心单次读数，也可以逐条减去预测。本题 **6 条读数**的最大绝对误差，直线为 0.003067500，二次式为 0.000312375。以 1500000 档为例，两条挠度读数只差 0.00004，但直线对档均值的预测偏差超过 0.003。组内重复可以帮助估计读数散布，整组留出可以暴露曲线形状带来的误差。

三个留出档都位于拟合载荷的最小值和最大值之间，所以结果支持本题的区间内模型比较。这里两轮原始测量都按载荷递增，手册指出这种次序难以辨认时间漂移。若根据这三档选择二次式，评估选定曲线在新测量中的表现可以再安排独立测量，并把载荷顺序和测量时间记录下来。[NIST 手册 §4.6.1.1 的采集过程](https://www.itl.nist.gov/div898/handbook/pmd/section6/pmd611.htm)

## 变式｜换一轮读数，模型比较会怎样？

保持四个拟合载荷档和三个留出载荷档。先用第一轮在拟合档的四条读数估计两条曲线，再预测第二轮在留出档的三条读数。交换两轮后复算。每行用三个原表挠度单位的绝对误差取平均，分母为 3。这样同时保留了轮次差异和未见载荷条件。

| 拟合轮 → 留出轮 | 直线的平均绝对误差 | 二次式的平均绝对误差 |
| --- | ---: | ---: |
| 第一轮 → 第二轮 | 0.001733333 | 0.000254583 |
| 第二轮 → 第一轮 | 0.001378333 | 0.000167167 |

每种轮次划分下，二次式在这三个区间内载荷档的误差都较小。左、右两列应在同一行比较。上一节用的是每档两次读数的均值，这里检验的是另一轮的单次读数。这是同一份数据内的敏感性检查。要进一步检验时间漂移，可以打乱或交错下一轮的载荷顺序，并记录实际测量时间。[NIST 手册的测量顺序说明](https://www.itl.nist.gov/div898/handbook/pmd/section6/pmd611.htm)

## 变式｜从挠度反查载荷

把留出表中 1.09150 这条单次读数代入 $\hat y(z)=1.09150$。在本题的拟合范围 $-3\le z\le 3$ 内，两式都单调递增，可以用二分法反查，再用 $x=1500000+450000z$ 换回载荷。直线反查约为 **1504245**，二次式反查约为 **1499933**，可与该次记录的已知载荷 1500000 对照。这里算的是点估计。要给未知载荷附上区间，NIST 的示例从挠度的预测区间反推载荷范围。[NIST 手册 §4.6.1.10 的反向校准](https://www.itl.nist.gov/div898/handbook/pmd/section6/pmd61a.htm)

## 用 Python 复算

```python
from statistics import mean


def predict(z, coefficients):
    intercept, slope, curvature = coefficients
    return intercept + slope * z + curvature * z ** 2


def fit_models(fit_rows):
    a = mean(y for _, y in fit_rows)
    b = sum(z * y for z, y in fit_rows) / 20
    c = sum((z ** 2 - 5) * y for z, y in fit_rows) / 64
    return {"直线": (a, b, 0.0), "二次式": (a - 5 * c, b, c)}


data = [
    (150_000, 0.11019, 0.11052),
    (600_000, 0.43899, 0.43886),
    (1_050_000, 0.76562, 0.76596),
    (1_500_000, 1.09146, 1.09150),
    (1_950_000, 1.41599, 1.41613),
    (2_400_000, 1.73947, 1.73965),
    (2_850_000, 2.06128, 2.06177),
]
groups = [((load - 1_500_000) / 450_000, (first, second))
          for load, first, second in data]
fit = [(z, mean(readings)) for z, readings in groups[::2]]
holdout = groups[1::2]

for name, coefficients in fit_models(fit).items():
    group_errors, reading_errors = [], []
    for z, readings in holdout:
        predicted = predict(z, coefficients)
        group_errors.append(mean(readings) - predicted)
        reading_errors.extend(value - predicted for value in readings)
    print(name, "档残差", *(f"{error:+.9f}" for error in group_errors))
    print("档均绝对误差", f"{mean(map(abs, group_errors)):.9f}")
    print("单次最大绝对误差", f"{max(map(abs, reading_errors)):.9f}")

    reading = 1.09150
    low, high = fit[0][0], fit[-1][0]
    for _ in range(40):
        midpoint = (low + high) / 2
        if predict(midpoint, coefficients) < reading:
            low = midpoint
        else:
            high = midpoint
    estimated_load = 1_500_000 + 450_000 * (low + high) / 2
    print("反查载荷", f"{estimated_load:.0f}")

for train_sweep, test_sweep in ((0, 1), (1, 0)):
    sweep_fit = [(z, readings[train_sweep]) for z, readings in groups[::2]]
    for name, coefficients in fit_models(sweep_fit).items():
        error = mean(
            abs(readings[test_sweep] - predict(z, coefficients))
            for z, readings in holdout
        )
        print(f"第 {train_sweep + 1} 轮拟合 → 第 {test_sweep + 1} 轮留出", name, f"{error:.9f}")
```

[理科和数学练习记录](../obsidian/starter-note.md)
