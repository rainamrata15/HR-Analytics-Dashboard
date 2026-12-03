# HR Analytics Dashboard -- Employee Attrition Analysis

## Project Overview

This project focuses on analyzing employee data to understand workforce
distribution, employee attrition, and HR-related trends using Microsoft
Power BI.

An interactive HR Analytics Dashboard was developed to monitor key
workforce metrics, identify employee attrition patterns, and explore
factors associated with employee turnover.

The dashboard provides insights into employee demographics, departments,
job roles, monthly income, overtime, and years at the company.

The main objective is to help HR management make data-driven decisions,
identify potential employee retention challenges, and improve workforce
planning.

## Business Problem

Organizations often face challenges in managing employee retention,
understanding workforce distribution, and identifying factors associated
with employee attrition.

The objective of this project is to analyze HR data and answer the
following business questions:

-   What is the overall employee attrition rate?
-   Which department has the highest employee attrition?
-   Which age group experiences the highest attrition?
-   Which job roles have the highest number of employee exits?
-   How is overtime associated with employee attrition?
-   What are the average employee age, monthly income, and years at the
    company?

The analysis aims to provide meaningful insights that can help HR
management identify potential retention issues and make informed
workforce decisions.

## Tools & Technologies

-   **Microsoft Power BI:** Used to create the interactive HR Analytics
    Dashboard and visualize employee data.
-   **DAX (Data Analysis Expressions):** Used to create eight measures
    for calculating key HR metrics and analyzing employee attrition.

## Data Cleaning

The HR dataset was prepared in Power BI before creating the dashboard.

The following steps were performed:

-   Removed unnecessary columns: `EmployeeCount`, `Over18`, and
    `StandardHours`.
-   Verified the dataset structure and column names.
-   Checked `EmployeeNumber` to confirm that all 1,470 employee records
    had unique IDs.
-   Retained 1,470 employee records and 32 relevant columns for
    analysis.

## DAX Measures

Created eight DAX measures to calculate key HR metrics:

1.  **Total Employees:** Calculates the total number of employees
    (1,470).
2.  **Attrition Count:** Counts employees who left the organization
    (237).
3.  **Attrition Rate:** Calculates the percentage of employees who left
    (16.12%).
4.  **Active Employees:** Calculates the number of employees still
    working (1,233).
5.  **Average Age:** Calculates the average employee age (36.92 years).
6.  **Average Monthly Income:** Calculates the average monthly income
    (6.50K in dataset units).
7.  **Average Years at Company:** Calculates the average employee tenure
    (7.01 years).
8.  **Overtime Attrition Rate:** Calculates the attrition rate among
    employees working overtime (30.53%).

## Key Insights

The HR Analytics Dashboard revealed the following insights:

1.  **Department:** Research & Development had the highest attrition
    count.
2.  **Age Group:** Employees aged 25--34 had the highest attrition
    count.
3.  **Job Role:** Laboratory Technicians had the highest attrition
    count.
4.  **Overtime:** Employees working overtime had an attrition rate of
    30.53%.
5.  **Average Age:** The average employee age was 36.92 years.
6.  **Average Monthly Income:** The average monthly income was 6.50K in
    dataset units.
7.  **Employee Tenure:** The average years at the company was 7.01
    years.

## HR Recommendations

Based on the analysis, the following recommendations can help improve
employee retention:

1.  **Research & Development:** Review employee satisfaction, workload,
    and career growth opportunities.
2.  **Age Group 25--34:** Provide better career development, mentorship,
    and engagement opportunities.
3.  **Laboratory Technicians:** Review compensation, working conditions,
    and career progression.
4.  **Overtime:** Monitor overtime hours and improve workload
    distribution to support work-life balance.
5.  **Employee Retention:** Conduct regular feedback sessions and exit
    interviews to understand employee concerns.
6.  **Workforce Planning:** Use employee age, income, and tenure
    insights to improve HR planning and retention strategies.

## Conclusion

This project demonstrates how Microsoft Power BI and DAX can be used to
analyze HR data and create an interactive dashboard.

The analysis helped identify employee attrition patterns across
departments, age groups, job roles, and overtime categories.

The findings can help HR management understand potential retention
challenges, improve employee engagement, monitor workload, and support
better workforce planning.

Overall, this project demonstrates practical skills in data analysis,
data visualization, DAX calculations, and deriving meaningful business
insights.
