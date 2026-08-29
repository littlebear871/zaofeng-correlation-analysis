# zaofeng-correlation-analysis

A skill that computes **Pearson** and **Spearman** correlations from a CSV or Excel file, and returns result tables, heatmaps, and a recommendation on which coefficient you should actually report.

Version v0.1 · [中文文档](README_CN.md)

---

## Important: no variable synthesis

This skill computes correlations between **existing raw variables only**. It does **not** synthesize, merge, average, factor, or otherwise compose variables.

Concretely, it will not average items into a dimension score, will not compute sum scores, will not extract factor scores, and will not create any derived variable.

If you need composite variables, build them in your source data first, then hand the file (with the composite columns included) to this skill.

---

## Features

- Pearson and Spearman in a single run, each with coefficients, p-values, and pairwise sample size n
- Automatic numeric column detection; ID, timestamp, and constant columns are dropped with a warning
- Variable diagnostics that classify each column as binary, Likert/ordinal, discrete count, or continuous, then combine skewness, kurtosis, normality tests, and outlier ratio into a method suggestion
- Per-pair method recommendation, aggregated into one overall recommendation
- Pearson and Spearman heatmaps saved as **separate** PNG files
- Multi-sheet Excel workbook ready for papers and reports
- Pairwise or listwise missing-data handling
- Chinese font auto-detection across Windows, macOS, and Linux

---

## Repository layout

```
zaofeng-correlation-analysis/
├── SKILL.md                         Skill definition, loaded by WorkBuddy
├── scripts/
│   └── correlation_analysis.py      Core analysis script
└── references/
    └── method-selection.md          Detailed Pearson vs Spearman guidance
```

The remaining files at the repository root are sample outputs:

| File | Description |
| --- | --- |
| `zaofeng-correlation-analysis-v0.1.zip` | Installable skill package for WorkBuddy |
| `相关性分析结果_示例.xlsx` | Full Excel result generated from simulated data |
| `Pearson相关性热力图_示例.png` | Pearson heatmap sample |
| `Spearman相关性热力图_示例.png` | Spearman heatmap sample, saved separately |

---

## Requirements

Python 3.9 or higher.

Required:

```
pandas
numpy
matplotlib
openpyxl
```

Optional:

```
scipy
```

Without scipy the script falls back to a built-in t-test and normal approximation. Results stay usable, but install scipy for exact p-values.

```bash
pip install pandas numpy matplotlib openpyxl scipy
```

---

## Usage

### Command line

```bash
python scripts/correlation_analysis.py -i data.xlsx --exclude id
```

### Arguments

| Argument | Meaning | Default |
| --- | --- | --- |
| `-i`, `--input` | Input file, required. Supports csv, xlsx, xlsm | — |
| `--sheet` | Excel sheet name or index | first sheet |
| `--columns` | Comma-separated columns to analyze | all numeric columns |
| `--exclude` | Comma-separated columns to exclude | none |
| `--methods` | `both`, `pearson`, or `spearman` | `both` |
| `--na-mode` | Missing data handling, `pairwise` or `listwise` | `pairwise` |
| `--alpha` | Significance level | `0.05` |
| `--decimal` | Decimal places for coefficients | `3` |
| `--output-dir` | Output directory | `<input>_相关性分析结果/` |
| `--no-heatmap` | Skip heatmap generation | off |
| `--no-coerce` | Do not auto-convert text columns that look numeric | off |

### Examples

Exclude ID and timestamp columns, analyze everything else:

```bash
python scripts/correlation_analysis.py -i survey.xlsx --exclude id,submit_time
```

Analyze only selected variables:

```bash
python scripts/correlation_analysis.py -i data.csv --columns income,spending,satisfaction,loyalty
```

Use listwise deletion so every pair shares the same n:

```bash
python scripts/correlation_analysis.py -i data.xlsx --na-mode listwise
```

Spearman only, no heatmaps:

```bash
python scripts/correlation_analysis.py -i data.xlsx --methods spearman --no-heatmap
```

---

## Output files

### 相关性分析结果.xlsx

| Sheet | Contents |
| --- | --- |
| 说明 | Data source, missing-data handling, recommended method, reasons, strength thresholds, disclaimer |
| 变量诊断 | Per column: valid n, missing count, unique values, skewness, kurtosis, normality test, outlier count, detected type, suggested method |
| 相关对明细 | One row per variable pair with Pearson and Spearman coefficients, p-values, significance stars, strength, direction, and per-pair recommendation, sorted by absolute strength |
| Pearson_相关系数(r) | Pearson correlation matrix |
| Pearson_显著性p值 | Pearson p-value matrix |
| Pearson_样本量n | Pearson pairwise n matrix |
| Spearman_相关系数(rho) | Spearman correlation matrix |
| Spearman_显著性p值 | Spearman p-value matrix |
| Spearman_样本量n | Spearman pairwise n matrix |

### Heatmaps

`Pearson相关性热力图.png` and `Spearman相关性热力图.png` are written as two separate files, never merged into one figure. Coefficients and significance stars are annotated in the cells; the diagonal is left blank. Above 16 variables the cell values are suppressed for readability, so rely on the Excel tables.

### result.json

Machine-readable full result with four top-level sections: `meta`, `variables`, `pairs`, and `outputs`. Heatmap paths live under `outputs.heatmaps`, keyed by method name.

---

## Choosing Pearson or Spearman

The script decides automatically. The full rule set is in `references/method-selection.md`; the short version:

Prefer **Spearman** when:

- Variables are Likert or ordinal scales
- Variables are binary
- Distributions are visibly skewed
- Outliers are present
- The relationship is monotonic but not linear
- Sample size is small, n below 30

Prefer **Pearson** when:

- Both variables are continuous
- Distributions are approximately normal
- No meaningful outliers
- The relationship is roughly linear

The overall recommendation is the majority vote across all variable pairs. In practice, report the recommended method as primary and use the other as a robustness check.

### Effect size

Thresholds follow Cohen (1988).

| Absolute value | Strength |
| --- | --- |
| >= 0.50 | strong |
| 0.30 – 0.49 | moderate |
| 0.10 – 0.29 | weak |
| < 0.10 | negligible |

### Significance stars

| Marker | Meaning |
| --- | --- |
| `*` | p < 0.05 |
| `**` | p < 0.01 |
| `***` | p < 0.001 |

---

## Installing as a WorkBuddy skill

Download `zaofeng-correlation-analysis-v0.1.zip` and import it in WorkBuddy. Once installed, trigger it in plain language:

```
Run a correlation analysis on this survey data
```

The skill surfaces the no-synthesis disclaimer first, confirms the file and variable scope, then runs and interprets the results.

To install manually, unzip and place the `zaofeng-correlation-analysis` directory under `~/.workbuddy/skills/`.

---

## Caveats

- Constant columns (zero variance) and non-numeric columns are dropped automatically, with a warning
- A text column is auto-converted when at least 95% of its non-empty cells parse as numbers; disable with `--no-coerce`
- Under pairwise deletion, each pair may have a slightly different n; listwise uses complete rows only
- Correlation is not causation. Interpretation still depends on your research design

---

## Version

Current version: v0.1.

The version is maintained in three places and must be bumped together:

1. The `version` field in `SKILL.md` frontmatter
2. The `VERSION` constant at the top of `scripts/correlation_analysis.py`
3. The package filename, e.g. `zaofeng-correlation-analysis-v0.1.zip`

The version is also written into the 说明 sheet of the output workbook and into `result.json` under `meta.version`, so any result can be traced back to the version that produced it.

---

## License

MIT License
