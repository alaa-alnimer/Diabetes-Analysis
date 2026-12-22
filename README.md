# Diabetes Analysis : Excel Dashboard

An Excel analysis of 96,146 patient records that looks at how the diabetes rate differs by age, gender and BMI in adults: data cleaning, outlier handling, pivot tables and a dashboard.

<img width="993" height="692" alt="dashboard" src="https://github.com/user-attachments/assets/d0769a4d-9d6c-4d6d-abfb-44a198536273" />

---

## Data Collection:

**Data source:** Diabetes prediction dataset - [Mohammed Mustafa (Kaggle Diabetes Dataset)
]([url](https://www.kaggle.com/datasets/iammustafatz/diabetes-prediction-dataset))

The Excel workbook is too large to host on GitHub, so every cleaning step needed to reproduce the results is documented below.

**Tools:** Excel, Pivot Tables, Pivot Charts 

**Scope:** This analysis was specified for age groups 18 and above (79,458 records)

--- 

## The Business Questions:

1-Which age groups have the highest diabetes rate?

2-Which gender has the highest diabetes rate?

3-Is a higher BMI associated with a higher diabetes rate, and does this hold within each age group?

--- 

## Data:

The raw file contained 100,000 records and 9 columns: Gender, Age, Hypertension, Heart_disease, Smoking_history, BMI, HbA1c_level, Blood_glucose_level, Diabetes. 

After cleaning, 96,146 records remain. Of these, 79,458 are adults and make up the analysis sample.

--- 

## Data Cleaning:

Every step was logged with the number of affected rows, and the original data was kept untouched in a separate sheet.

- **Blanks:** no blanks were found in the original data set. 70 BMI values were later set to blank as outliers.

- **Duplicates:** 3854 duplicates were found (identical in all columns) and removed from the data set (100,000 --> 96,146). 
 The data set did not include any patientID so  duplicates were identified by matching all fields.

- **Outliers:** 
 - HbA1c (3.5 to 9) and blood glucose (80 to 300) are considered plausible and no changes made.

 - BMI below 15 (61 rows)  and above 80 ( 7 rows) were considered outliers and set to blank (68 cells); The rows were kept. 

- Age: ages below 1 year are valid (deciaml years e.g. 0.08). under 18 rows (16688) are kept in the data but excluded from the analysis, because BMI categories do not apply to children.

**Grouping:**

- `BMI_groups`: Underweight < 18.5, Normal < 25, Overweight < 30, Obese ≥ 30, adults only; categories follow the CDC adult BMI categories

- `HbA1c_level_group`: Normal < 5.7, Prediabetes 5.7–6.4, Diabetes ≥ 6.5

- `Smoking_group Never`:, Current, Former = former + not current, Ever (unspecified), No Info.

- `Age_group`: 18-39, 40-59, 60+

**Gender:** Female, Male and Other (18 rows). "Other" kept but excluded from gender comparisons because of its small size.

**Binary fields:** diabetes, hypertension and heart disease are 0/1 flags and were given readable labels. The dataset doesn't record diabetes type. Averaging the 0/1 diabetes column gives the diabetes rate for each group.

---

## Key findings (adults 18+)

Overall, **10.6%** of adults (8,400 of 79,458) have diabetes.

**By age group**

| Age group | Diabetes rate |
|---|---|
| 18–39 | 2.3% |
| 40–59 | 10.0% |
| 60+ | 20.5% |

The rate roughly doubles with each step up in age group.

**By gender**

| Gender | Diabetes rate |
|---|---|
| Female | 9.2% |
| Male | 12.7% |

**By BMI group**

| BMI group | Diabetes rate |
|---|---|
| Underweight | 4.1% |
| Normal | 4.8% |
| Overweight | 8.6% |
| Obese | 18.5% |

**BMI within each age group** (to check whether the BMI result is just an effect of age):

| Age group | Normal | Overweight | Obese |
|---|---|---|---|
| 18–39 | 1.2% | 1.6% | 5.3% |
| 40–59 | 3.7% | 7.2% | 17.6% |
| 60+ | 12.1% | 17.4% | 32.4% |

The diabetes rate rises with BMI in every age group, and is highest among obese adults aged 60 and over (32.4%). 

---

## Limitations

- **Association, not cause.** The data shows that diabetes rates are higher in some groups; it cannot show that age, gender or BMI cause diabetes.
- **Diabetes type is not recorded**, so type 1 and type 2 cannot be separated.
- The underweight group is small, so its rates are less stable than those of the other BMI groups.
- Gender "Other" (18 rows) is too small for comparison and is excluded from that chart.
- Some thresholds (BMI below 15 or above 80) are analyst judgment calls and are documented above.

