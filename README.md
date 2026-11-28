# HR Employee Attrition Analysis

An end-to-end analysis of employee attrition using Python and Power BI, built to find which factors are most associated with employees leaving.

## Business Question
Which factors are most associated with employee attrition, and what can the company do about them?

## Dataset
- IBM HR Analytics Employee Attrition & Performance dataset
- 1,470 employees, 35 original columns
- Overall attrition rate: **16.1%** (237 employees)

## Tools
Python (Pandas), Jupyter Notebook, Power BI (DAX, slicers)

## Process
1. **Cleaning (Python):** dropped constant or ID columns (EmployeeCount, Over18, StandardHours, EmployeeNumber), created AttritionFlag, and added AgeGroup, IncomeBand and TenureBand.
2. **Modeling (Power BI):** DAX measures for Total Employees, Attrition Count, Attrition Rate, Avg Income, and Avg Years in Company.
3. **Dashboard:** 4 pages with synced slicers for Department, Gender and Marital Status.

## Dashboard
### Overview
![Overview](Images/overview.PNG)
### Drivers
![Drivers](Images/Drivers.PNG)
### Satisfaction
![Satisfaction](Images/satifactions.PNG)
### Insights
![Insights](Images/insights.PNG)

## Key Findings
| Factor | Finding |
|---|---|
| Overtime | 30.5% attrition vs. 10.4% without overtime |
| Job role | Sales Representatives highest at 39.8% |
| Income | 29.3% in the lowest income band vs. about 10% in the highest |
| Age | 35.8% in the 18-25 group vs. 9.2% in the 36-45 group |
| Work-life balance | 31.3% at level 1 vs. 14.2% at level 3 |
| Job satisfaction | 22.8% at level 1 vs. 11.3% at level 4 |

## Recommendations
- Cap overtime hours and distribute workloads more evenly.
- Review commissions, onboarding and conditions for Sales Representatives.
- Review the pay structure for the lowest income band.
- Strengthen onboarding and mentoring for junior employees.
- Run regular satisfaction surveys and follow up on low scores.

## Limitations
- Findings show correlation, not causation.
- Some groups are small, so their rates can be volatile.
- The dataset is a fictional IBM dataset, not real company data.

## Files
- `data/`: raw and cleaned data
- `notebooks/`: cleaning and EDA
- `powerbi/`: dashboard file
- `images/`: dashboard screenshots
