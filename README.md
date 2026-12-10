# China-

理科和数学

从可复算的小例题开始，练习把题目条件写成数学模型，再用数据、单位和边界条件检查结果。例题可直接在 GitHub 或任意 Markdown 编辑器中阅读。[理科和数学练习记录](obsidian/starter-note.md)

## 第一次练习

1. 用第 2 秒和第 8 秒的两组位置数据写出匀速模型，再用模型预测第 5 秒的位置。先算一遍自己的结果，再打开解答。[用两点建立匀速模型](examples/constant-speed-model.md)
2. 记录一条完整的检验结果。第 5 秒预测为 3.30 m，观测为 3.40 m，绝对差 0.10 m，符合题设的 0.15 m 容差。再用第 6 秒的两种观测复核容差边界。[匀速模型的变式练习](examples/constant-speed-model.md)
3. 把所用数据、推导、验收标准和结果填入练习记录。若根据一次检验修改了模型，为更新后的预测再找一组独立观测。[理科和数学练习记录](obsidian/starter-note.md)

## 学习路径

### 建模与边界

| 练习目标 | 例题 |
| --- | --- |
| 用两点估计速度，保留观测检验预测，再比较容差边界。 | [用两点建立匀速模型](examples/constant-speed-model.md) |
| 把价目表写成分段函数，反推预算可买的页数，再以相邻整数页复核两次价格排序变化。 | [按页计费，哪种打印方案更便宜？](examples/piecewise-printing-cost.md) |

### 质检、抽样与验收

| 我要回答的问题 | 练习 |
| --- | --- |
| 已知报警，怎么计算这件物品有缺陷的概率？ | [从四格表核对条件概率的分母](examples/conditional-probability-alarm.md) |
| 已选定报警阈值，换一批数据后还符合验收条件吗？ | [先在开发批选阈值，再用独立批验收](examples/threshold-holdout-validation.md) |
| 已经拿到漏报计数，证据是否支持固定工况下的漏报率高于 25%？ | [同样漏报 27%，证据有多强？](examples/binomial-miss-rate.md) |
| 尚未抽样，多少缺陷件能在误判率限制下达到目标功效？ | [按显著性水平和功效设计样本量](examples/binomial-test-design.md) |
| 一次也没漏报，仍然可能有多高的漏报率？ | [用零漏报反推单侧置信上限](examples/binomial-zero-event-limit.md) |
| 组内零件共用报警状态时，计算应按件还是按组？ | [对照 60 件和 6 个独立组的上限](examples/binomial-clustered-zero-event-limit.md) |
| 同一件分别用两套规则检测，怎样比较漏报率？ | [依据不一致的配对结果做精确检验](examples/paired-alarm-comparison.md) |
| 漏报上限和预算必须同时达标，哪套已锁定的规则可以验收？ | [在不同部署缺陷率下核算验收条件](examples/alarm-decision-cost.md) |

先学四格表和独立批验收，再按问题选择检验、样本量规划或置信上限。比较复用同一批样本的两套规则时，在记录里注明逐件配对关系。报告漏报上限时，写出独立抽样单位以及采用的单侧置信水平。[理科和数学练习记录](obsidian/starter-note.md)

### 测量与校准

| 练习目标 | 例题 |
| --- | --- |
| 用空盘重复称量估计零点，用留出的砝码检查修正。 | [秤每次的读数很接近，为什么还要检查零点？](examples/balance-repeatability-zero-offset.md) |
| 用读数波动、共用零点估计和载荷响应计算合成不确定度。 | [从零点修正到不确定度预算](examples/balance-uncertainty-budget.md) |
| 按载荷整组留出测量，比较两条校准曲线，再从挠度反查载荷。 | [用 NIST Pontius 实测数据练习校准](examples/pontius-load-cell-calibration.md) |

## 复算与记录

- **手算。** 保留原始数据、单位和每个比例的分母。遇到阈值时，用原始计数或未舍入的数值判断，再按所需精度报告结果。
- **Python。** 将例题的 `python` 代码块复制到 `recalculate.py`，在该目录运行 `python3 recalculate.py`，将输出对照正文或末尾的示例输出。代码使用 Python 3.8 及以上版本的标准库，所需数据放在代码里。可以先复算 200 件和 2,000 件两个样本的二项右尾概率。[同样漏报 27%，证据有多强？](examples/binomial-miss-rate.md)
- **资料溯源。** 匀速、打印计费、质检和称量例题使用题设模拟数据或规则。Pontius 校准题用 NIST 实测数据的子集，题内提供原始数据链接、记录序号、取样规则和保留的小数位。[Pontius 数据与留出规则](examples/pontius-load-cell-calibration.md)

## 在 Obsidian 中使用

1. 在 GitHub 打开练习记录，下载原始 `.md` 文件。若从 Pull Request 进入，请在它的来源分支浏览文件。[理科和数学练习记录](obsidian/starter-note.md)
2. 把文件放入知识库。若还要一起读例题，可在同一分支的页面选择 **Code → Download ZIP**，解压后把 `examples/` 和 `obsidian/` 两个目录并排放在知识库中，以保留相对链接。[Obsidian 知识库帮助](https://help.obsidian.md/Files+and+folders/Manage+vaults)
3. 为每道题复制一份空白记录，按题目重命名并填写标题、日期和进度。正文保留题源、建模数据、检验数据、判断标准和适用范围。

## 新增例题

把题目放在 `examples/` 中，在题内注明数据是实测、模拟或来自可定位的资料。提供题设、可复核的推导和一次边界或留出检验，再在上方最合适的学习路径中添加链接。若附复算代码，记录运行所需的环境和可对照的输出。
