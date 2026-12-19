# HR Workforce Performance & Attrition Dashboard

## Overview
This project analyzes human resources and employee attrition data in Power BI to evaluate workforce metrics, employee satisfaction, and attrition patterns across departments, job roles, compensation bands, tenure groups, age brackets, and overtime status.

## Dataset & Fields Analyzed
Key fields in the cleaned `HR_Data` table include:
- **Employee Identifiers & Demographics:** `EmployeeID`, `Age`, `AgeGroup`, `Gender`, `MaritalStatus`, `DistanceFromHome`
- **Role, Department & Travel:** `Department`, `JobRole`, `Education`, `BusinessTravel`, `Overtime`
- **Compensation & Tenure:** `MonthlyIncome`, `IncomeBand`, `YearsAtCompany`, `YearsInCurrentRole`, `YearsSinceLastPromotion`, `YearsWithCurrentManager`, `TenureBand`
- **Engagement, Satisfaction & Attrition:** `JobSatisfaction`, `EnvironmentSatisfaction`, `WorkLifeBalance`, `JobInvolvement`, `PerformanceRating`, `TrainingTimesLastYear`, `Attrition`

## Data Preparation & Transformation (Power Query)
- Verified column data types and confirmed 100% valid, 0% error, and 0% empty records across the inspected fields.
- Applied value replacements and deduplicated records by `EmployeeID` (`Table.Distinct(#"Replaced Value2", {"EmployeeID"})`) to ensure unique employee entries.
- Prepared grouped/categorical fields (such as `AgeGroup`, `IncomeBand`, and `TenureBand`) to support clear workforce segmentation.

## Key Metrics & Analysis Areas
- **Headline KPIs:** Total Employees, Employee Exit / Attrition Count, Attrition Rate (overall donut/KPI showing 5.13% on the visible view), Average Monthly Income, and Average Tenure.
- **Attrition Breakdowns:** Attrition rate across `Department`, `JobRole`, `Overtime`, `IncomeBand`, `AgeGroup`, and `TenureBand`.
- **Performance & Experience:** Average performance rate by `Department` and employee satisfaction/work-life balance factors.

## Tools Used
- Microsoft Power BI (Power Query & Interactive Report View)
- Report navigation tabs for `Dashboard`, `Insights`, and `Recommendations`
-
