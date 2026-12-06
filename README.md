# China-
理科和数学

从可复算的小例题开始，练习把题目条件写成数学模型，再用数据、单位和边界条件检查结果。

## 学习路径

1. 先根据两组位置数据列出匀速模型，再用独立数据检验。变式会检查误差恰好等于容差时怎么判断，进阶题会比较两个模型在不同观测下的结果。[用两点建立匀速模型](examples/constant-speed-model.md)
2. 用两张模拟打印价目表写出分段函数，反推预算能打多少页，再找两种方案交替便宜的边界。[分段计费练习](examples/piecewise-printing-cost.md)
3. 用一批模拟质检数据列出四格表，计算报警后有缺陷的概率，再改变整体缺陷率，用计数与贝叶斯公式互查。[报警后，零件有缺陷的概率是多少？](examples/conditional-probability-alarm.md)
4. 对同一批零件比较两种报警阈值，记下选中的规则、代价和漏报率上限，再用另一批数据验收。[两种报警阈值，怎样用独立批次来检验？](examples/threshold-holdout-validation.md)
5. 用二项分布比较两个同样漏报 27% 的样本，检验在固定工况下证据有多强。[同样漏报 27%，证据有多强？](examples/binomial-miss-rate.md)
6. 在取样前根据误判上限与目标功效，算出所需缺陷件数和临界漏报次数。[抽多少缺陷件，才能检出漏报率升高？](examples/binomial-test-design.md)
7. 比较两组零漏报的试验，反推漏报率的单侧上限和最低计划样本量。[零次漏报，能支持多低的漏报率？](examples/binomial-zero-event-limit.md)
8. 核对同组缺陷件怎样共用报警状态，再按独立组复算零漏报的上限和下轮抽样量。[60 件零漏报，为什么只能按 6 组计算？](examples/binomial-clustered-zero-event-limit.md)
9. 用重复称量计算散布和零点偏移，再用留出的砝码检查修正。[秤每次的读数很接近，为什么还要检查零点？](examples/balance-repeatability-zero-offset.md)
10. 把均值的波动、共用的零点估计和载荷响应放入同一份不确定度预算。[从零点修正到不确定度预算](examples/balance-uncertainty-budget.md)
11. 用 NIST 的载荷校准实测数据拟合两条曲线，按载荷整组留出两次读数，再复算预测与反查误差。[同一载荷测两次，怎样留出校准数据？](examples/pontius-load-cell-calibration.md)
12. 在同一批缺陷件上比较两套已固定的报警规则，按件配对，复算漏报率差与精确检验。[同一批缺陷件，怎样比较两套报警规则？](examples/paired-alarm-comparison.md)
13. 将漏报上限与复检预算一起用于验收，复算缺陷率变化时哪项条件会先触线。[漏报更少，哪套报警规则可以验收？](examples/alarm-decision-cost.md)

做题时记录条件、推导和检验结果。复盘时注明每个比率的分母，并用未参与建模的数据检验新预测。[理科和数学练习记录](obsidian/starter-note.md)

## 在 Obsidian 中使用

1. 打开练习记录的 GitHub 文件页，下载原始 `.md` 文件。[理科和数学练习记录](obsidian/starter-note.md)
2. 将文件放入 Obsidian 知识库的笔记目录，打开并按题目重命名。已有本地笔记目录时，可以直接把该文件夹作为知识库打开。[Obsidian 知识库帮助](https://help.obsidian.md/Files+and+folders/Manage+vaults)
3. 在顶部属性填写标题、日期和进度，在正文记录题目来源与检验结果。下次练习可以继续复制空白记录。

如果要一起读这些例题，把 `examples/` 和 `obsidian/` 两个目录放在知识库的同一个目录下，保留例题与练习记录之间的链接。

新增例题时，请注明数据是实测、模拟或来自可定位的资料，并给出可复核的推导与检验。
