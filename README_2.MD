# Jhalawar Mass Screening — Exploratory Data Analysis (`df2`)

A GitHub-ready summary of the exploratory data analysis performed on **`df2`** (`3,850` scanned patients × `22` columns) from `Jhalawar_mass_screening.ipynb` (screening window visible in dataset: **August 2024 – January 2025**).

> **Scope & Grounding Note:** Exact counts referenced from the notebook session are clearly marked; where exact sub-counts were not printed in the chat history, reproducible Python snippets are included so contributors can regenerate every table and figure directly from `df2`.

---

## Table of Contents

1. [Dataset Overview](#dataset-overview)
2. [Demographic Breakdown (Sex & Age)](#demographic-breakdown-sex--age)
3. [Occupational Profile (Professions)](#occupational-profile-professions)
4. [Pre-Existing Conditions & Lifestyle Habits](#pre-existing-conditions--lifestyle-habits)
5. [Co-Occurrence & Overlap Analysis](#co-occurrence--overlap-analysis)
6. [Screening Outcomes (`Test_Result`)](#screening-outcomes-test_result)
7. [Key Takeaways & Caveats](#key-takeaways--caveats)
8. [Reproducible Notebook Pipeline](#reproducible-notebook-pipeline)

---

## Dataset Overview

| Metric | Value |
| :--- | :--- |
| **Dataset variable** | `df2` |
| **Total scanned patients** | `3,850` |
| **Total columns** | `22` |
| **Key demographic fields** | `S_No`, `Name`, `Sex`, `Age`, `Age_Group` |
| **Oral photo / exam flags** | `Photo_Lip`, `Photo_Gum`, `Photo_Tongue`, `Indoor`, `Outdoor` |
| **Clinical & habit fields** | `BP`, `Diabetes`, `Other_Illness`, `Tobacco`, `Smoking`, `Liquor` |
| **Reporting & QA fields** | `Report_Ref_No`, `Test_Date`, `Test_Month`, `Test_Result`, `Data_Flags` |

### Data Quality Notes
- Missing values exist in several fields (e.g., `Smoking blank`, `Photo_Gum blank` tracked in `Data_Flags`).
- Profession labels contain casing/whitespace and spelling variants (e.g., `Farmer` vs. `Farmar`, `House Wife` vs. `Hosue Wife`), so normalization (`strip().title()`) is recommended before grouping.
- **Target harmonization:** The single `Unclear` record in `Test_Result` was mapped to `Negative` (`3,818 Negative`, `31 Suspect`, `1 Unclear` → `3,819 Negative`, `31 Suspect`).

---

## Demographic Breakdown (Sex & Age)

### Sex Distribution
| Sex | Count | Share (%) |
| :--- | ---: | ---: |
| **Male (`M`)** | 3,061 | 79.5% |
| **Female (`F`)** | 789 | 20.5% |
| **Total** | **3,850** | **100.0%** |

### Age Distribution (10-Year Bins, Male vs. Female)
From the notebook's 10-year binned grouped bar chart:

| Age Group | Male (`M`) | Female (`F`) |
| :--- | ---: | ---: |
| `0-10` | 1 | 1 |
| `10-20` | 127 | 42 |
| `20-30` | 864 | 190 |
| `30-40` | 740 | 194 |
| `40-50` | 537 | 140 |
| `50-60` | 392 | 93 |
| `60-70` | 271 | 85 |
| `70-80` | 112 | 36 |
| `80-90` | 16 | 7 |
| `90-100` | 1 | 1 |

- **Peak screening cohorts:** Working-age adults in **`20-30`** and **`30-40`** make up the largest share of scans for both males and females.

---

## Occupational Profile (Professions)

- **Distinct cleaned categories:** `23` profession groups (led by **Labourer** at `1,178` patients).
- **Visualization guidance:** Use a **horizontal bar chart** when displaying all 23 categories with count + percentage labels; use a **vertical bar chart** with rotated x-axis labels only when axis inversion is specifically required for slide/layout parity.

---

## Pre-Existing Conditions & Lifestyle Habits

Tracked parameters: **`BP`**, **`Diabetes`**, **`Mouth Ulcers`**, **`Tobacco`**, **`Smoking`**, and **`Liquor`**.

- **Headline `Yes` totals noted in analysis:**
  - `BP`: `49` Yes (`3,801` No)
  - `Diabetes`: `10` Yes
  - `Mouth Ulcers`: `529` Yes
  - `Tobacco`: `2,089` Yes
  - `Smoking`: `458` Yes
- **Sex-stratified reporting:** Compute within-sex prevalence (`Male Yes / 3,061` and `Female Yes / 789`) alongside overall `%` so male-skewed occupations do not mask female-specific patterns.
- **Profession-wise comparison:** Filter to `n >= 15` (configurable) when plotting heatmaps of `Smoking`, `Liquor`, `Tobacco`, `BP`, and `Diabetes` to avoid small-sample volatility.

---

## Co-Occurrence & Overlap Analysis

- **3-set Venn diagrams (`matplotlib_venn`):** Effective for **`Smoking`, `Liquor`, and `Tobacco`** (e.g., `Tobacco` alone `1,951`, `Smoking` alone `336`, `Liquor` alone `31`, `Smoking + Tobacco` `95`, `Liquor + Tobacco` `19`, `Smoking + Liquor` `3`, all three `24`).
- **Why 5-set and 6-set Venn diagrams are avoided:** Adding `BP` and `Diabetes` (and `Mouth Ulcers`) creates up to `32–64` regions with sparse tails (e.g., `Diabetes` `n = 10`), causing severe label overlap.
- **Recommended multi-set view:** Combination summary table + **co-occurrence matrix & bar chart** (and `upsetplot` with `show_counts=''` if avoiding the `matplotlib`/0-D scalar `TypeError`).

---

## Screening Outcomes (`Test_Result`)

- **Post-cleaning distribution:** `3,819` **Negative** (`99.19%`) and `31` **Suspect** (`0.81%`).
- **Profession concentration (from notebook output):** The `31` `Suspect` cases appeared across **Labourer** (`11`), **Farmer** (`10`), **Private Job** (`5`), **Housewife** (`4`), and **Driver** (`1`).
- **Risk-factor testing:** Pair `Suspect` rate (`Yes` vs. `No`) bar charts with **Fisher's exact test** and odds ratios (plus multivariable logistic regression adjusting for `Age` and `Sex`) because `Suspect` is a rare event.

---

## Key Takeaways & Caveats

1. **Tobacco dominates exposure** in the screened cohort, while **`Housewife`** cases (`4` `Suspect`) highlight that non-tobacco/low-habit groups still require clinical screening (including `Mouth Ulcers`).
2. **Small denominators** (e.g., `Driver` `1/31`, `Diabetes` `10` total) should be reported with exact numerators/denominators rather than over-interpreted as standalone risk rankings.
3. **Reproducibility:** Preserve a `Data_Flags` audit trail whenever imputing `Unclear -> Negative` or merging misspelled occupation strings.

---

## Reproducible Notebook Pipeline

```python
import numpy as np
import pandas as pd

# 1. Harmonize Test_Result (1 Unclear -> Negative)
res = df2["Test_Result"].astype(str).str.strip()
df2["Test_Result"] = res.replace(r"(?i)^unclear$", "Negative", regex=True)

# 2. Clean Profession & Sex
prof_col = "Profession" if "Profession" in df2.columns else "profession"
prof_clean = df2[prof_col].fillna("Blank / Missing").astype(str).str.strip().str.title()
sex_clean = df2["Sex"].astype(str).str.strip().str.upper()

# 3. Sex counts & %
sex_summary = pd.DataFrame({
    "Count": sex_clean.value_counts(),
    "Pct": sex_clean.value_counts(normalize=True).mul(100).round(2),
})

# 4. 10-year age bins (Male vs Female)
ages = pd.to_numeric(df2["Age"], errors="coerce")
bins = range(0, 101, 10)
labels = [f"{i}-{i+10}" for i in range(0, 100, 10)]
age_bins = pd.cut(ages, bins=bins, labels=labels, right=False)
age_table = pd.crosstab(age_bins, sex_clean).rename(columns={"M": "Male", "F": "Female"})

# 5. Univariate Suspect rates + Fisher's exact test
from scipy.stats import fisher_exact

params = ["Smoking", "Liquor", "Tobacco", "BP", "Diabetes"]
is_suspect = df2["Test_Result"].eq("Suspect")
rows = []
for col in params:
    is_yes = df2[col].astype(str).str.strip().str.upper().eq("Y")
    tbl = [
        [int((is_yes & is_suspect).sum()), int((is_yes & ~is_suspect).sum())],
        [int((~is_yes & is_suspect).sum()), int((~is_yes & ~is_suspect).sum())],
    ]
    odds, p_val = fisher_exact(tbl)
    rows.append({"Parameter": col, "Odds_Ratio": round(odds, 2), "p_fisher": round(p_val, 4)})
fisher_df = pd.DataFrame(rows)
```
