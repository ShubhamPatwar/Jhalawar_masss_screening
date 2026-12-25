# Data Analysis of a Mass Oral Cancer Screening Program

Screening data from the Jhalawar region of Rajasthan, India. The analysis code is in [`EDA.ipynb`](EDA.ipynb).

## Objective
To identify which groups of people are more likely to be flagged as **suspect** for potentially malignant oral disorders.

Jhalawar was selected because of its high tobacco consumption (based on prior research) and because the government is encouraging people to get checked for pre-cancerous changes.

## Screening device
Screening used **OralScan**, a handheld optical imaging device from Sascan Meditech. It images the oral cavity **non-invasively** and reports each person as *Suspect* or *Normal* (recorded here as `Negative`). It supports early detection of potentially malignant sites; it does not diagnose cancer.

Published accuracy figures differ between sources:

| Source | Sensitivity | Specificity |
|---|---|---|
| [Manufacturer-reported](https://sascan.in/optical-device-detects-oral-cancer/) | 97% | 92% |
| [Multi-centre validation (company-reported)](https://sascan.in/start-up-develops-device-for-early-spotting-of-oral-cancers/) | 83% | 72% |
| [Independent prospective study](https://www.sciencedirect.com/science/article/abs/pii/S2212555824000772) | 43% | reported as poor |


## Resources

- [Click here for the EDA notebook and code](EDA.ipynb)
- [Click here for the dataset (Excel)](data/Dataset_jhalawar.xlsx)

## Dataset
About 4,000 people were screened; 3,850 records are in the consolidated dataset, dated 27 Aug 2024 to 18 Jan 2025.

| Group | Columns |
|---|---|
| Identifiers | `S_No`, `Name`, `Report_Ref_No` |
| Demographics | `Sex`, `Age`, `Age_Group`, `Profession`, `Indoor`, `Outdoor` |
| Photo of | `Photo_Lip`, `Photo_Gum`, `Photo_Tongue` |
| Health | `BP`, `Diabetes`, `Other_Illness` (includes mouth ulcers) |
| Habits | `Tobacco`, `Smoking`, `Liquor` |
| Screening | `Test_Date`, `Test_Month`, `Test_Result` |

The dataset is not included in this repository because it contains personal health information.

## Data cleaning

* Removed multi-row Excel header artifacts (`Unnamed` sub-headers) and derived `Age_Group` and `Test_Month` from `Age` and `Test_Date`.
* Standardised `Sex`, `Yes`/`No` habit and illness indicators (`BP`, `Diabetes`, `Smoking`, `Liquor`, `Tobacco`), and occupation spelling variants (such as `Farmar` → `Farmer` and `Hosue Wife` → `Housewife`).
* Captured `Mouth Ulcers` mentions (including typos such as `Mouse Ulcers` and notes in `Other_Illness`) alongside `Photo_Lip`, `Photo_Gum`, and `Photo_Tongue` flags.
* Preserved all **3,850** scanned records; kept missing fields blank, logged them in `Data_Flags`, and harmonized the single `Unclear` `Test_Result` into `Negative` (`3,819 Negative`, `31 Suspect`).
* Flagged potential duplicates and conflicting entries in `Data_Flags` for auditability rather than silently dropping rows.


## Findings

### Sex Distribution
![Number of Males and Females Scanned](assets/sex_distribution.png)

- **3,061 males (79.5%)** and **789 females (20.5%)** were scanned out of **3,850** total records.

### Age Distribution by Sex
![Age Distribution by Sex (10-Year Bins)](assets/age_by_sex.png)

- **Working-age peak:** Both sexes peak in **`20-30`** (864 males, 190 females) and **`30-40`** (740 males, 194 females), making young-to-mid-career adults the core of the screening drive.
- **Female peak shifts slightly older:** While male counts drop noticeably from `20-30` (864) to `30-40` (740), female counts are essentially tied between `20-30` (190) and `30-40` (194).
- **Gradual tail into older risk brackets:** Screening tapers steadily after `40-50` (537 M / 140 F), with smaller but clinically relevant older cohorts in `60-70` (271 M / 85 F) and `70-80` (112 M / 36 F), plus sparse extremes (`0-10` and `90-100`, 1 M / 1 F each).
- **Sex imbalance persists across every bin:** Males outnumber females in every 10-year bracket—most visibly in occupational/field cohorts like `20-30` (~4.5:1) and `30-40` (~3.8:1)—so age-adjusted comparisons are safer than raw count comparisons.

### Distribution by Profession
![Distribution of Scanned Patients by Profession](assets/profession_distribution.png)

| Profession | Count | Percentage |
| :--- | ---: | ---: |
| Labourer | 1,178 | 30.6% |
| Farmer | 939 | 24.4% |
| Housewife | 601 | 15.6% |
| Inmate | 330 | 8.6% |
| Private Job | 304 | 7.9% |
| Student | 217 | 5.6% |
| Government Job | 112 | 2.9% |
| Lawyer | 62 | 1.6% |
| Shopkeeper | 43 | 1.1% |
| Driver | 31 | 0.8% |
| Owner | 10 | 0.3% |
| Teacher | 8 | 0.2% |
| Self Employed | 2 | 0.1% |
| Factory Owner | 2 | 0.1% |
| Worker | 2 | 0.1% |
| Staff Worker | 2 | 0.1% |
| Job | 1 | 0.0% |
| Pandit | 1 | 0.0% |
| Marketing | 1 | 0.0% |
| Painter | 1 | 0.0% |
| Lab Technician | 1 | 0.0% |
| Business | 1 | 0.0% |
| Supervisor | 1 | 0.0% |

- **Top-heavy cohort:** **Labourer** (30.6%) and **Farmer** (24.4%) together account for **55.0%** of all scanned patients, and adding **Housewife** (15.6%) covers **70.6%**.
- **Institutional & service pockets:** **Inmate** (330, 8.6%) is a notable fourth-largest group, reflecting facility-level screening rather than purely open-community outreach.
- **Long tail & label hygiene:** The bottom 13 professions each represent ≤ 0.3% (including near-duplicate/ambiguous labels like `Worker`, `Staff Worker`, `Job`, and `Business`), so merging synonyms before modeling is worth noting.

### Overlap of Tobacco, Smoking, and Liquor by Gender

![Overlap of Tobacco, Smoking, and Liquor by Gender](assets/venn_habits_by_sex.png)

| Overlap Region | Total Population (`n=3,850`) | Male (`n=3,061`) | Female (`n=789`) |
| :--- | ---: | ---: | ---: |
| **Tobacco only** | 1,951 | 1,822 | 129 |
| **Smoking only** | 336 | 295 | 41 |
| **Liquor only** | 31 | 27 | 4 |
| **Tobacco + Smoking** | 95 | 89 | 6 |
| **Tobacco + Liquor** | 19 | 17 | 2 |
| **Smoking + Liquor** | 3 | 1 | 2 |
| **All three (Tobacco + Smoking + Liquor)** | 24 | 22 | 2 |

- **Tobacco dominates usage:** Across the screened cohort, `1,951` participants report Tobacco only (plus `138` more across dual/triple overlaps), far ahead of Smoking only (`336`) and Liquor only (`31`).
- **Multi-habit overlap is heavily male:** Nearly all combined usage occurs in males—including `89/95` Tobacco + Smoking cases, `17/19` Tobacco + Liquor cases, and `22/24` triple-habit cases.
- **Female usage is lower and mostly single-habit:** Most female users report a single habit (`129` Tobacco only, `41` Smoking only, `4` Liquor only), with only `12` total female participants across dual and triple overlaps.

### Top 12 Overlaps: Smoking, Liquor, Tobacco, BP, and Diabetes

![Top 12 Overlaps: Smoking, Liquor, Tobacco, BP, and Diabetes](assets/top_12_overlaps_5_factors.png)

| Rank | Combination | Patients | Share of Cohort (%) |
| ---: | :--- | ---: | ---: |
| 1 | Tobacco | 1,930 | 50.13% |
| 2 | Smoking | 334 | 8.68% |
| 3 | Tobacco + Smoking | 85 | 2.21% |
| 4 | Liquor | 30 | 0.78% |
| 5 | Tobacco + Smoking + Liquor | 24 | 0.62% |
| 6 | Tobacco + Liquor | 19 | 0.49% |
| 7 | Tobacco + BP | 16 | 0.42% |
| 8 | BP | 16 | 0.42% |
| 9 | Tobacco + Smoking + BP | 10 | 0.26% |
| 10 | Diabetes (isolated / tail) | 4 | 0.10% |
| 11 | Smoking + Liquor | 3 | 0.08% |
| 12 | Diabetes (isolated / tail) | 2 | 0.05% |

- **Single-habit dominance:** Isolated **Tobacco** (`1,930`) and **Smoking** (`334`) are the top two combinations by a wide margin, with **Tobacco + Smoking** (`85`) third.
- **Comorbidities are sparse:** **BP** and **Diabetes** appear mostly alongside tobacco or in very small counts (e.g., `Tobacco + BP` `16`, `BP` `16`, `Tobacco + Smoking + BP` `10`, `Tobacco + BP + Diabetes` `4`, `Diabetes` `2` in the visible `combo_table` slice).

### Smoking, Liquor, Tobacco, BP & Diabetes by Profession (n >= 15)

> **Why `n >= 15` (filtered in the heatmap):** Professions with very small counts (such as single-record or near-duplicate entries in the long tail) can produce extreme percentage swings—for example, `1` case in a group of `2` reads as `50%`—and sparse conditions like `BP` and `Diabetes` amplify that noise. Applying `n >= 15` keeps the heatmap focused on groups large enough for stable prevalence comparisons (from `Driver`, `n=31`, up to `Labourer`, `n=1,178`), while excluded low-count categories remain documented in the full distribution table and `Data_Flags` audit trail.

![Smoking, Liquor, Tobacco, BP & Diabetes by Profession](assets/profession_habits_heatmap.png)

| Profession (`n`) | Smoking | Liquor | Tobacco | BP | Diabetes |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **Driver** (`n=31`) | 3.2% | 0.0% | 80.6% | 0.0% | 0.0% |
| **Labourer** (`n=1178`) | 11.4% | 4.9% | 74.8% | 0.8% | 0.2% |
| **Farmer** (`n=939`) | 21.7% | 0.9% | 67.4% | 2.1% | 0.5% |
| **Shopkeeper** (`n=43`) | 11.6% | 0.0% | 65.1% | 2.3% | 0.0% |
| **Private Job** (`n=304`) | 6.6% | 0.7% | 61.8% | 0.7% | 0.0% |
| **Inmate** (`n=330`) | 9.7% | 0.9% | 41.8% | 0.0% | 0.0% |
| **Student** (`n=217`) | 8.3% | 0.5% | 34.6% | 0.9% | 0.0% |
| **Lawyer** (`n=62`) | 3.2% | 0.0% | 30.6% | 11.3% | 1.6% |
| **Government Job** (`n=112`) | 9.8% | 1.8% | 20.5% | 0.9% | 0.0% |
| **Housewife** (`n=601`) | 4.8% | 0.5% | 10.6% | 0.7% | 0.2% |

- **Tobacco is highest in field & transit roles:** **Driver** (`80.6%`), **Labourer** (`74.8%`), **Farmer** (`67.4%`), and **Shopkeeper** (`65.1%`) show the steepest tobacco prevalence, whereas **Housewife** (`10.6%`) is the lowest.
- **Smoking & liquor outliers:** **Farmer** has the highest smoking rate (`21.7%`), while **Labourer** stands out for liquor (`4.9%`).
- **Clinical conditions are sparse—with one notable outlier:** `BP` and `Diabetes` stay under `2.5%` in most groups, except **Lawyer** (`n=62`), which shows elevated reported `BP` (`11.3%`) and `Diabetes` (`1.6%`).

### Suspect Screening Outcomes (`Test_Result`)

#### Suspect Rate by Risk Factor (Yes vs. No)
![Suspect Test_Result Rate by Risk Factor (Yes vs. No)](assets/suspect_rate_by_risk_factor.png)

| Risk Factor | Factor = Y (`Suspect %`) | Factor = N (`Suspect %`) | Interpretation |
| :--- | ---: | ---: | :--- |
| **Smoking** | 0.44% | 0.85% | Lower suspect rate among smokers than non-smokers in univariate view |
| **Liquor** | 2.60% | 0.77% | Highest relative enrichment among the five factors (`~3.4x` vs. `No`) |
| **Tobacco** | 1.10% | 0.45% | More than double the suspect rate of non-tobacco users (`~2.4x`) |
| **BP** | 0.00% | 0.82% | No suspect cases recorded in the `BP = Y` group |
| **Diabetes** | 0.00% | 0.81% | No suspect cases recorded in the `Diabetes = Y` group |

#### Profession-Wise Habit Prevalence vs. Suspect Count
![Overall Habit Prevalence and Suspect Count by Profession](assets/profession_habits_vs_suspect.png)

- **Liquor and tobacco show the strongest univariate lift:** **Liquor (`2.60%` vs. `0.77%`)** and **Tobacco (`1.10%` vs. `0.45%`)** have higher `Suspect` rates when `Yes`, whereas **BP** and **Diabetes** have `0.00%` `Suspect` counts in this cohort.
- **Volume vs. rate across professions:** The **31** `Suspect` cases concentrate in high-volume or male-heavy groups (such as **Labourer** and **Farmer**), while **Housewife** still contributes `Suspect` cases despite lower overall tobacco/liquor prevalence.
- **Confouding & rare-event caveat:** Because `Suspect` is only `0.81%` (`31 / 3,850`) overall, verify these univariate gaps with **Fisher's exact test** and age/sex-adjusted logistic regression before claiming causal risk.

#### Mouth Ulcers vs. `Test_Result` (Counts & Suspect Detection Rate)
![Patients by Mouth Ulcer & Test_Result and Suspect Detection Rate](assets/mouth_ulcer_suspect_rate.png)

| Group | Negative | Suspect | Total | Suspect (%) |
| :--- | ---: | ---: | ---: | ---: |
| **Mouth Ulcer (Yes)** | 511 | 18 | 529 | 3.40% |
| **No Mouth Ulcer** | 3,308 | 13 | 3,321 | 0.39% |

- **Strong enrichment in ulcer cases:** Patients with mouth ulcers account for **18 of the 31** `Suspect` results (`3.40%` detection rate vs. `0.39%` without mouth ulcers—an **8.96× odds ratio**).
- **Volume vs. rate contrast:** Most `Suspect`-free patients fall in the non-ulcer group (`3,308` Negative), yet ulcer-positive patients are flagged at nearly **9×** the rate.

## Conclusion & Critical Analysis: Tobacco Use, Farming/Labour Occupations, and Oral Cancer Risk

> **Bottom Line (Partially True — Supported for *volume*, Not Yet Proven for *true risk*):** In this screening dataset (`EDA`, `n = 3,850`), **Labourers** (`11` of `31` Suspect cases) and **Farmers** (`10` of `31`) account for the majority of **`Suspect`** flags (**67.7%** combined), and **Tobacco** shows higher univariate `Suspect` enrichment (**1.10%** vs. **0.45%**). However, calling them *more prone to oral cancer* based on these counts alone overstates what the data can prove.

### Why the Statement Is Partially Supported
- **Count concentration:** **Labourer** (`11`) and **Farmer** (`10`) make up **21 of the 31** `Suspect` results.
- **Exposure alignment:** Both occupations have high **Tobacco** prevalence in the cohort (**74.8%** for Labourers, **67.4%** for Farmers), and **Tobacco** users overall have a higher `Suspect` rate than non-users (**~2.4×** in univariate checks).

### Why You Should Qualify It as a Data Scientist
1. **Exposure & sampling bias (denominator effect):** **Labourer** (`30.6%`) and **Farmer** (`24.4%`) together represent **55.0%** of all scanned patients—so high `Suspect` counts partly reflect who showed up to be screened, not necessarily higher per-person hazard.
2. **Unmeasured confounders:** The analysis has not yet adjusted for **Age**, **Sex**, **Liquor**, **cumulative duration/intensity**, or **Mouth Ulcers** (which showed **3.40%** vs. **0.39%** `Suspect` detection—an **8.96×** odds ratio in cell `[99]`).
3. **Screening flag ≠ confirmed cancer:** `Test_Result == Suspect` is an **initial screening flag**, not a histopathological oral cancer diagnosis.
4. **Counter-examples in the cohort:** **Private Job** (`5`), **Housewife** (`4`), and **Driver** (`1`) also produced `Suspect` cases, showing risk is not exclusive to outdoor/manual roles.

### Recommended Repo Wording
- **Avoid:** *"People eating tobacco and working as farmers or labourers are more prone to oral cancer."*
- **Use:** *"In the `df2` screening cohort, `Suspect` flags are heavily concentrated among **Labourers** (`11/31`) and **Farmers** (`10/31`), alongside elevated **Tobacco** exposure; however, because these groups also dominate screening volume and **Mouth Ulcers** shows strong enrichment (`3.40%` vs. `0.39%`), confirming true elevated risk requires **denominator-normalized rates**, **Fisher's exact / multivariable logistic regression** (adjusting for Age, Sex, and habits), and **clinical confirmation**."*
