
# HR Employee Attrition Analysis | Microsoft Excel

## Project Overview

An end-to-end HR data analysis project using Microsoft Excel to identify employee attrition patterns, evaluate workforce retention, and provide actionable business recommendations through an interactive dashboard.

## Tools & Skills

- Microsoft Excel
- Data Cleaning and Validation
- Exploratory Data Analysis
- Feature Engineering
- Excel Tables
- IF, IFS, XLOOKUP, COUNTIF
- PivotTables and PivotCharts
- Dynamic KPI Cards
- Interactive Slicers
- Dashboard Design
- Business Reporting

## Dataset Overview

- Dataset: IBM HR Analytics Employee Attrition
- Total Employees: 1,470
- Original Columns: 35
- Missing Values: 0
- Duplicate Employee IDs: 0

## Data Preparation

- Validated data quality and numerical ranges.
- Removed three constant columns.
- Created seven calculated features:
  - Attrition Flag
  - Age Group
  - Salary Group
  - Tenure Group
  - Distance Group
  - Job Satisfaction Level
  - Work-Life Balance Level

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Employees | 1,470 |
| Employees Left | 237 |
| Retained Employees | 1,233 |
| Attrition Rate | 16.12% |
| Retention Rate | 83.88% |
| Average Age | 36.92 years |
| Average Monthly Income | 6,502.93 |
| Average Tenure | 7.01 years |

## Dashboard Preview

![HR Employee Attrition Dashboard](visualizations/HR_Attrition_Dashboard.png)

## Dashboard Features

### Dynamic KPI Cards
- Total Employees
- Employees Left
- Attrition Rate
- Retention Rate

### Interactive Charts
- Attrition Rate by Department
- Attrition Rate by Salary Group
- Attrition Rate by Overtime
- Attrition Rate by Age Group
- Attrition Rate by Job Satisfaction
- Attrition Rate by Tenure Group

### Interactive Slicers
- Department
- Gender
- Overtime

All six charts and four KPI cards respond dynamically to slicer selections.

## Key Business Insights

- Overall employee attrition is 16.12%.
- Sales has the highest departmental attrition rate at 20.63%.
- Employees in the low-salary group experience higher attrition.
- Employees working overtime show substantially higher attrition than those who do not.
- Employees aged 18–24 have the highest age-group attrition rate.
- Employees with low job satisfaction experience higher attrition.
- Employees in the early stages of their tenure require greater retention attention.

## Business Recommendations

- Review employee workload and overtime requirements.
- Evaluate compensation and salary progression.
- Strengthen onboarding and early employee engagement.
- Introduce mentoring and career development programmes.
- Conduct regular employee satisfaction surveys.
- Investigate retention challenges within the Sales department.

## Project Structure

    hr-employee-attrition-analysis/
    ├── data/
    │   └── Original dataset
    ├── visualizations/
    │   └── HR_Attrition_Dashboard.png
    ├── HR_Employee_Attrition_Analysis.xlsx
    └── README.md

## How to Use

1. Download the Excel workbook.
2. Open it using Microsoft Excel.
3. Navigate to the HR_Dashboard worksheet.
4. Use the slicers to explore employee attrition patterns.
5. Review the HR_Insights worksheet for business recommendations.

## Limitations

The dataset represents a fictional employee population. The findings demonstrate associations rather than proven causal relationships. The attrition rate represents the proportion of employees marked as having left, not an annual attrition rate.

## Conclusion

This project demonstrates practical Excel data analytics skills, including data preparation, exploratory analysis, interactive dashboard development, and translating analytical findings into business recommendations.

## Author

Anil Kumar | Data Analyst
