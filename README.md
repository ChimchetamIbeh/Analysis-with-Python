# Analysis-with-Python
End-to-end data cleaning and EDA on a synthetic HR dataset using Python, pandas, and Matplotlib.
# Customer Data Analysis with Python
---

## Project Overview

This project demonstrates a complete data analysis workflow in Python — from raw, messy data through to cleaned, structured data and meaningful visualizations. The dataset contains 1,500 rows and 19 columns of employee records with a wide range of data quality issues intentionally embedded to simulate real-world conditions.

---

## Dataset

- **Source:** Synthetic (AI-generated practice dataset)
- **Original size:** 1,500 rows × 19 columns
- **Cleaned size:** 1,427 rows × 21 columns

**Columns include:** CustomerID, FirstName, LastName, Gender, Age, DateOfBirth, Email, Phone, City, Country, JoinDate, Salary, Department, JobTitle, PerformanceScore, YearsExperience, IsActive, Rating, Notes

---

## Project Structure

```
customer-da-python/
│
├── dirty_dataset.csv          # Raw dataset (synthetic)
├── DA_with_python.ipynb       # Main analysis notebook
└── README.md
```

---

## Workflow

### Step 1 — Library Imports
Imported `pandas` and `numpy` for data manipulation.

### Step 2 — Dataset Exploration & Problem Identification

**Exploration methods used:**
- `df.shape` — confirmed 1,500 rows and 19 columns
- `df.head()` / `df.tail()` — verified data loaded correctly
- `df.dtypes` — all columns were stored as `object` type

**Problems identified:**
- **73 duplicate rows**
- **Missing values** ranging from 20 to 480 per column
- **Inconsistent casing** across name, gender, city, country, department, and job title columns
- **Data variations** — e.g. gender recorded as `Female`, `female`, `FEMALE`, `f`, `F`, `Woman`
- **String attachments** in numeric columns — e.g. `"30 years"` in the Age column
- **Mixed date formats** across DateOfBirth and JoinDate columns
- **Invalid email formats** and placeholder text values
- **Incomplete phone numbers**

### Step 3 — Data Cleaning

| Issue | Action Taken |
|---|---|
| Duplicate rows | Removed with `drop_duplicates()` |
| Inconsistent casing | Standardized to title case using `lambda` + `str.title()` |
| Date columns | Parsed to `datetime64` with `pd.to_datetime(..., format='mixed')` |
| Salary | Stripped `$` and `,` symbols, converted to `float64`, negatives converted to positive with `.abs()` |
| Age | Stripped non-numeric characters; outliers outside 18–70 set to `NaN` |
| PerformanceScore | Stripped `%` symbols; values above 100 set to `NaN` |
| YearsExperience | Negative values replaced with calculated experience (from JoinDate) for active employees; inactive negatives set to `NaN` |
| IsActive | Standardized to `True`/`False` using a replacement dictionary |
| Country | Consolidated variations (`US`, `U.S.A`, `America`) to `United States` |
| Gender | Consolidated variations (`Woman`, `F`, `Man`, `M`) to `Female`/`Male` |
| Rating | Mapped text values (`poor`, `excellent`) to numeric equivalents |

**Null filling strategy:**
- Text columns → `'Unknown'`
- Numeric columns → column median
- Notes → `'No Notes'`
- Phone → `'Unspecified'`
- Date columns → left as `NaT`

**Column engineering:**
- Merged `FirstName` + `LastName` into a single `FullName` column
- Renamed `CustomerID` to `EmployeeID`
- Created `AgeRange`, `ExperienceRange`, and `SalaryRange` binned columns using `pd.cut()`

### Step 4 — Visualization

Created visualizations across three themes using `matplotlib.pyplot`:

**Demographics**
- Gender Distribution (pie chart)
- Age Distribution — full and median-excluded (histogram + horizontal bar chart)
- IsActive Status Distribution (pie chart)

**Salary Analysis**
- Average Salary by Gender and Department (grouped bar chart)
- Employee Count by Job Title and Salary Range (grouped bar chart)
- Average Salary by Experience Range (bar chart)

**Performance Analysis**
- Average Performance Score and Rating by Gender and Department (bar charts)
- Average Performance Score and Rating by Experience Range and Department (bar charts)
- Average Performance Score and Rating by Age Range and Department (bar charts)

---

## Key Insights

- **Gender split** was nearly balanced — Female 39.6%, Male 39.5%, Unknown 21.0%
- **42.3% of employees** were inactive, suggesting potential retention or turnover issues
- **Salary variation across experience levels was minimal**, indicating experience may not be a strong salary driver
- **Males in Finance** had the highest average performance score (~60)
- **Marketing** was the strongest performing department across nearly all dimensions
- The **45–59 age group** had the highest workforce concentration, signalling an ageing workforce

---

## Recommendations

1. **Improve data collection practices** — enforce mandatory field completion to reduce null rates
2. **Investigate employee inactivity** — conduct exit interviews and engagement surveys to address 42.3% inactivity
3. **Conduct a pay equity audit** — small but present gender salary gaps warrant formal review
4. **Replicate Marketing best practices** — study what drives consistently high performance in that department
5. **Plan for workforce succession** — high concentration of 45–59 and 60+ employees signals upcoming retirement risk
6. **Restructure experience-based compensation** — minimal salary variation across experience levels may reduce incentive for growth

---

## How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/ChimchetamIbeh/<repo-name>.git
   cd <repo-name>
   ```

2. Install dependencies
   ```bash
   pip install pandas numpy matplotlib
   ```

3. Open the notebook
   ```bash
   jupyter notebook DA_with_python.ipynb
   ```

> The dataset path in the notebook references a local file. Update the path in the `pd.read_csv()` call to match your local setup, or place `dirty_dataset.csv` in the same folder as the notebook.
