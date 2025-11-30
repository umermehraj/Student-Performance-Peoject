# Educational Equity & Student Performance Analytics Dashboard

## 1. Project Overview

This project analyzes student academic performance data to identify **equity gaps**, understand **predictors of success**, and build **actionable visualizations** for instructors and academic advisors.

The work simulates the responsibilities of a **Research Data Analyst / CEE Analyst** at a university center for teaching and learning (such as the **UC Davis Center for Educational Effectiveness**). It combines:

- Data cleaning and management  
- Statistical analysis (group comparisons, regression)  
- Equity and inclusion–focused analytics  
- Dashboard design for non-technical stakeholders  
- Clear, plain-language reporting

---

## 2. Objectives

**Primary Objectives**

1. Identify key demographic, socio-economic, and behavioral factors associated with student academic performance.
2. Quantify and visualize **equity gaps** between student populations (e.g., gender, parental education, urban vs. rural).
3. Build a **regression model** to predict final course performance.
4. Develop a **faculty-facing dashboard** that allows users to explore patterns and gaps in student outcomes.
5. Communicate results in **accessible, non-technical language** suitable for instructors and academic leadership.

**Skills Demonstrated**

- Data wrangling and feature engineering (Python / Pandas)
- Statistical inference and modeling (t-tests, ANOVA, regression)
- Educational & equity-focused analytics
- Data visualization and dashboard design (Tableau / Power BI / Streamlit / Shiny)
- Technical documentation and reporting

---

## 3. Dataset

**Source**

- UCI Machine Learning Repository: *Student Performance Data Set*  
- Official description: student achievement in secondary education of two Portuguese schools.

**Files**

- `student-mat.csv` – Math course performance  
- `student-por.csv` – Portuguese language course performance  

You can work with one course or combine both.

**Key Variables (Examples)**

- **Demographics**  
  - `sex` – student’s gender  
  - `age` – age in years  
  - `address` – urban (`U`) vs rural (`R`)

- **Family & Socioeconomic Context**  
  - `Medu`, `Fedu` – mother’s and father’s education  
  - `famsup` – family educational support  
  - `internet` – internet access at home  

- **Behavior & School-related**  
  - `studytime` – weekly study time  
  - `absences` – number of school absences  
  - `Dalc`, `Walc` – weekday/weekend alcohol consumption  

- **Outcomes**  
  - `G1`, `G2`, `G3` – first, second, and final period grades (0–20)  

**Target Variable**

- `G3` – Final course grade (primary outcome used in modeling and analysis)

---

## 4. Research Questions

1. **Equity & Demographics**  
   - How does academic performance vary by gender, parental education, and urban vs rural residence?  
   - Are there noticeable equity gaps between these groups?

2. **Socioeconomic & Behavioral Factors**  
   - How do study time, absences, and alcohol consumption relate to final grades?  
   - Are students with more family or school support performing better?

3. **Predictive Modeling**  
   - Which variables are the strongest predictors of final academic performance (G3)?  
   - How well can we predict performance using a regression model?

4. **Decision Support for Instructors**  
   - How can we present these findings in a dashboard so that instructors and advisors can easily interpret and act on them?

---

## 5. Methodology

### 5.1 Data Cleaning & Preparation

Steps (implemented in `notebooks/01_data_cleaning.ipynb`):

- Load raw CSV files (`student-mat.csv`, `student-por.csv`)
- Inspect structure, types, and missingness
- Handle missing values and inconsistent categories
- Encode categorical variables:
  - Binary encodings (e.g., `sex`, `address`, `internet`)
  - One-hot encoding for multi-category fields (e.g., schools, parental jobs)
- Treat outliers in `absences`, `studytime`, and other skewed variables
- Create a clean, analysis-ready dataset saved as:
  - `data/processed/student_clean.parquet` (or `.csv`)

### 5.2 Exploratory Data Analysis (EDA)

Implemented in `notebooks/02_EDA.ipynb`:

- Summary statistics for all key variables
- Distribution plots (histograms / KDE) for grades and numeric predictors
- Group-wise summaries by:
  - Gender
  - Parental education groups
  - Urban vs rural
  - Internet access
- Correlation heatmap for numeric variables
- Initial observations about trends and potential equity gaps

### 5.3 Equity Gap Analysis

Implemented in `notebooks/03_equity_gap_analysis.ipynb`:

- **Group comparisons** for `G3` by:
  - Gender (`sex`)
  - Parental education (binned into low/medium/high)
  - Urban vs rural (`address`)
  - Internet access (`internet`)
- Statistical tests:
  - t-tests for two-group comparisons
  - ANOVA for multi-group comparisons
- Effect size calculations (e.g., Cohen’s d, mean differences)
- Summary tables with:
  - Group means
  - Mean differences
  - p-values
  - Brief interpretation in plain language

> This module directly mimics equity and student success analyses in an institutional research / CEE context.

### 5.4 Regression Modeling

Implemented in `notebooks/04_regression_model.ipynb`:

- Model: Multiple Linear Regression with `G3` as the outcome
- Candidate predictors:
  - Previous performance (`G1`, `G2`)
  - Demographics (gender, age, address)
  - Parental education
  - Study time, absences
  - Support indicators and other relevant factors
- Model evaluation:
  - R² and adjusted R²
  - Residual diagnostics
- Interpretation:
  - Identify the most influential predictors
  - Translate coefficients into practical, non-technical statements  
    (e.g., “Higher prior grades are strongly associated with higher final grades…”)

> Emphasis is on **clear explanation**, not just model performance.

---

## 6. Dashboard Design

The project includes a design for a **faculty-facing dashboard** (implemented in Tableau, Power BI, or a web framework like Streamlit/Shiny).

### 6.1 Dashboard Structure

1. **Overview**
   - Grade distribution (histogram / density plot)
   - Key summary statistics
   - Filters (e.g., by course type, if combined)

2. **Equity Gaps**
   - Bar charts of average `G3` by:
     - Gender
     - Parental education groups
     - Urban vs rural
   - Confidence intervals or error bars
   - Clear text annotations describing patterns

3. **Predictors of Success**
   - Visual representation of regression results:
     - Feature importance chart
     - Partial dependence–style plots
   - Explanations: “What factors matter most?”

4. **Behaviors & Risk Indicators**
   - Relationship between absences and grades
   - Relationship between study time and grades
   - Scatterplots or heatmaps with trend lines

### 6.2 Files

- `dashboard/` contains:
  - `tableau_workbook.twbx` or `powerbi.pbix`  
  - Or app code: `dashboard/app.py` (Streamlit) or Shiny app folder

---

## 7. Reporting

The project includes a **CEE-style written report** targeted at instructors, advisors, and academic leadership.

Located in `reports/` (e.g., `CEE_Style_Equity_Report.pdf`).

### Report Structure

1. **Executive Summary (Non-Technical)**
   - High-level findings
   - Key equity gaps
   - Actionable recommendations

2. **Methods (Technical but concise)**
   - Dataset
   - Cleaning steps
   - Analysis methods (group comparisons, regression)

3. **Findings**
   - Equity gap highlights with visuals
   - Predictors of performance
   - Behavioral indicators (e.g., absences)

4. **Recommendations**
   - Potential interventions or focus areas:
     - Targeted support for specific groups
     - Attendance and study habits
     - Advising strategies

5. **Appendix**
   - Detailed regression tables
   - Statistical test results
   - Data dictionary

---

## 8. Project Structure

```bash
.
├── data/
│   ├── raw/
│   │   ├── student-mat.csv
│   │   └── student-por.csv
│   └── processed/
│       └── student_clean.csv  # or .parquet
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_EDA.ipynb
│   ├── 03_equity_gap_analysis.ipynb
│   ├── 04_regression_model.ipynb
│   └── 05_dashboard_prep.ipynb
├── dashboard/
│   ├── tableau_workbook.twbx
│   ├── powerbi.pbix
│   └── app/   # optional: Streamlit or Shiny app
├── reports/
│   ├── CEE_Style_Equity_Report.pdf
│   └── Regression_Appendix.pdf
├── src/
│   ├── data_utils.py
│   ├── modeling_utils.py
│   └── viz_utils.py
├── requirements.txt
└── README.md
