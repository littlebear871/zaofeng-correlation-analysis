# zaofeng-correlation-analysis

Pearson 与 Spearman 相关性分析技能，读取 CSV 或 Excel 数据，同时输出两种相关系数的结果表格、热力图和方法选用建议。

版本 v0.1 · [English](README.md)

---

## 重要声明

本技能只对数据中**已有的原始变量**做两两相关性计算，**不做任何变量合成**。

不合并题项为维度均值，不计算总分，不提取因子得分，不生成任何派生变量。如果需要合成变量，请先在原始数据中完成合成，再把包含合成列的数据交给本技能。

---

## 功能

- 一次运行同时得到 Pearson 和 Spearman 两套结果，包含相关系数、p 值和成对样本量 n
- 自动识别数值列，过滤 ID、时间戳等无效列，自动排除常数列
- 变量类型诊断，区分二分类、Likert 量表、离散计数和连续变量，结合偏度、峰度、正态性检验和异常值比例给出建议方法
- 每个变量对单独给出方法建议，并汇总成全局推荐
- Pearson 与 Spearman 热力图分别保存为独立 PNG 文件
- Excel 多工作表输出，可直接用于论文和报告
- 支持成对删除和成列删除两种缺失值处理方式
- 自动适配中文字体，Windows、macOS、Linux 均可正常显示

---

## 目录结构

```
zaofeng-correlation-analysis/
├── SKILL.md                         技能定义文件，供 WorkBuddy 加载
├── scripts/
│   └── correlation_analysis.py      核心计算脚本
└── references/
    └── method-selection.md          Pearson 与 Spearman 选用细则
```

仓库根目录下的其他文件是示例输出：

| 文件 | 说明 |
| --- | --- |
| `zaofeng-correlation-analysis-v0.1.zip` | 技能安装包，可直接导入 WorkBuddy |
| `相关性分析结果_示例.xlsx` | 模拟数据跑出的完整 Excel 结果 |
| `Pearson相关性热力图_示例.png` | Pearson 热力图示例 |
| `Spearman相关性热力图_示例.png` | Spearman 热力图示例，与上图分开保存 |

---

## 环境要求

Python 3.9 及以上。

必需依赖：

```
pandas
numpy
matplotlib
openpyxl
```

可选依赖：

```
scipy
```

缺少 scipy 时脚本会自动降级为内置的 t 检验和正态近似算法，结果仍然可用，但建议装上 scipy 以获得精确 p 值。

安装方式：

```bash
pip install pandas numpy matplotlib openpyxl scipy
```

---

## 使用方法

### 命令行直接运行

```bash
python scripts/correlation_analysis.py -i 数据.xlsx --exclude 编号
```

### 参数说明

| 参数 | 含义 | 默认值 |
| --- | --- | --- |
| `-i`, `--input` | 输入文件路径，必填，支持 csv、xlsx、xlsm | 无 |
| `--sheet` | Excel 工作表名称或索引 | 第一个工作表 |
| `--columns` | 只分析指定列，逗号分隔 | 全部数值列 |
| `--exclude` | 排除指定列，逗号分隔 | 无 |
| `--methods` | `both`、`pearson` 或 `spearman` | `both` |
| `--na-mode` | 缺失值处理，`pairwise` 成对删除或 `listwise` 成列删除 | `pairwise` |
| `--alpha` | 显著性水平 | `0.05` |
| `--decimal` | 相关系数保留小数位 | `3` |
| `--output-dir` | 输出目录 | `输入文件名_相关性分析结果/` |
| `--no-heatmap` | 跳过热力图生成 | 关闭 |
| `--no-coerce` | 禁止自动转换看起来像数字的文本列 | 关闭 |

### 常用示例

排除编号列，分析其余全部数值列：

```bash
python scripts/correlation_analysis.py -i 问卷数据.xlsx --exclude 编号,提交时间
```

只分析指定变量：

```bash
python scripts/correlation_analysis.py -i data.csv --columns 收入,消费,满意度,忠诚度
```

成列删除缺失值，统一所有变量对的样本量：

```bash
python scripts/correlation_analysis.py -i data.xlsx --na-mode listwise
```

只算 Spearman，并且不输出热力图：

```bash
python scripts/correlation_analysis.py -i data.xlsx --methods spearman --no-heatmap
```

---

## 输出文件

运行后会在输出目录生成以下文件。

### 相关性分析结果.xlsx

| 工作表 | 内容 |
| --- | --- |
| 说明 | 数据来源、样本量处理方式、推荐方法、推荐理由、相关系数强度标准、重要声明 |
| 变量诊断 | 每个变量的有效样本量、缺失数、唯一值数、偏度、峰度、正态性检验、异常值数、疑似变量类型、建议方法 |
| 相关对明细 | 每个变量对一行，同时给出 Pearson 和 Spearman 的系数、p 值、显著性星号、强度、方向和该对的方法建议，按相关强度绝对值排序 |
| Pearson_相关系数(r) | Pearson 相关矩阵 |
| Pearson_显著性p值 | Pearson p 值矩阵 |
| Pearson_样本量n | Pearson 成对样本量矩阵 |
| Spearman_相关系数(rho) | Spearman 相关矩阵 |
| Spearman_显著性p值 | Spearman p 值矩阵 |
| Spearman_样本量n | Spearman 成对样本量矩阵 |

### 热力图

`Pearson相关性热力图.png` 和 `Spearman相关性热力图.png` 分别保存，不做合并。图中标注相关系数和显著性星号，对角线留空。变量数超过 16 个时图上不再显示数值，避免拥挤，此时以 Excel 表格为准。

### result.json

机器可读的完整结果，包含 `meta`、`variables`、`pairs` 和 `outputs` 四个部分。热力图路径在 `outputs.heatmaps` 下按方法名索引。

---

## 方法选用建议

脚本会根据数据特征自动判断，判断逻辑写在 `references/method-selection.md`，简要规则如下。

优先用 Spearman 的情况：

- 变量是 Likert 量表或等级数据
- 二分类变量
- 分布明显偏态，偏度绝对值较大
- 存在较多异常值
- 变量之间是单调但非线性的关系
- 样本量偏小，n 小于 30

优先用 Pearson 的情况：

- 两个变量都是连续变量
- 分布近似正态
- 无明显异常值
- 变量之间大致呈线性关系

全局变量推荐取所有变量对建议的多数结果。实际报告中建议以推荐方法为主，另一种方法作为稳健性交叉验证。

### 强度判定标准

采用 Cohen 1988 的阈值。

| 绝对值区间 | 强度 |
| --- | --- |
| 大于等于 0.50 | 强 |
| 0.30 到 0.49 | 中等 |
| 0.10 到 0.29 | 弱 |
| 小于 0.10 | 可忽略 |

### 显著性标记

| 标记 | 含义 |
| --- | --- |
| `*` | p 小于 0.05 |
| `**` | p 小于 0.01 |
| `***` | p 小于 0.001 |

---

## 作为 WorkBuddy 技能使用

下载 `zaofeng-correlation-analysis-v0.1.zip`，在 WorkBuddy 中导入安装。安装后直接用自然语言触发：

```
对这份问卷数据做相关性分析
```

技能会先提示变量合成的声明，确认文件和变量范围后再执行，最后给出结果解读和方法建议。

手动安装方式是把解压后的 `zaofeng-correlation-analysis` 目录放到 `~/.workbuddy/skills/` 下。

---

## 注意事项

- 常量列（方差为零）和非数值列会被自动剔除，脚本会给出警告
- 文本列若超过 95% 的非空单元格可以解析为数字，会被自动转换，用 `--no-coerce` 可关闭该行为
- 成对删除模式下每个变量对的 n 可能略有不同，成列删除模式只使用完整行
- 相关性不等于因果性，结果的解读仍需结合研究设计

---

## 版本

当前版本 v0.1。

版本号在三处同步维护，修改行为时需要一起更新：

1. `SKILL.md` frontmatter 中的 `version` 字段
2. `scripts/correlation_analysis.py` 顶部的 `VERSION` 常量
3. 打包文件名，例如 `zaofeng-correlation-analysis-v0.1.zip`

版本号会写入输出 Excel 的说明工作表和 `result.json` 的 `meta.version`，便于追溯某份结果由哪个版本生成。

---

## 许可

MIT License
