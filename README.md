# Walt Disney World Workforce Seasonality & Demand Analysis

## Project Overview

This project analyzes several years of my personal Walt Disney World payroll history to identify recurring busy and slow periods and explore whether historical work patterns can help indicate potential future workforce activity.

Because I do not have access to internal Disney attendance, staffing, scheduling, sales, or labor-demand data as a Cast Member, I used my personal payroll records as an accessible substitiute for workforce activity.

The goal is to identify seasonal trends, compare high- and low-activity periods, and explore whether periods of increased activity may be associated with greater staffing demand and potentially more available shifts.

## Objective

The objective of this project is to:

- Identify recurring busy and slow periods
- Compare monthly and year-over-year trends
- Explore seasonal workforce patterns
- Forecast possible future high- and low-activity periods
- Estimate when additional shifts may be more likely to become available

## Business Questions

- When do historical work patterns suggest higher and lower activity?
- Are there seasonal patterns that repeat from year to year?
- Which months or periods consistently show higher work/payroll activity?
- Can historical trends help estimate future busy and slow periods?
- Do higher-activity periods appear to align with greater work opportunities?

## Tools Used

- Microsoft Excel
- Tableau
- SQL (DB Fiddle)
- Lucidchart
- GitHub

## Dataset

The dataset contains 215 historical payroll records from 2022 through 2026. :contentReference[oaicite:0]{index=0}

The original data was created from my personal Walt Disney World payroll history and cleaned before being used for analysis.

Personally identifiable information and unnecessary sensitive payroll information were removed before publication.

Key fields used in the analysis include:

- Paystub ID
- Pay Date
- Year
- Month
- Quarter
- Week
- Period Start
- Period End
- Gross Pay
- Role / Department

## Data Availability & Limitations

As a Walt Disney World Cast Member, I do not have access to many of the internal datasets that would normally be used to measure business activity, such as:

- Park attendance
- Sales volume
- Labor forecasts
- Staffing demand
- Scheduling data
- Shift availability

Because of this limitation, I used my personal historical payroll records as an accessible proxy for workforce activity.

Higher payroll does not necessarily mean that Walt Disney World was busier. Payroll may also be affected by factors such as school (I was obtaining my Mater's at the time), personal availability, time off, overtime, pay increases, and special payments.

Another important consideration is that my role changed during the analysis period. In October 2025, I transitioned from Food & Beverage to Merchandise.

Because the two roles may differ in scheduling patterns, staffing needs, hours worked, and seasonal demand, changes in payroll after October 2025 may partly reflect this role transition rather than changes in overall Walt Disney World business activity.

For this reason, the analysis considers role changes when interpreting trends and avoids treating all payroll fluctuations as direct indicators of business volume.

This project therefore focuses on identifying patterns and possible relationships rather than claiming that payroll directly represents official Walt Disney World attendance, staffing, or operational demand.

## Analysis Workflow

The project follows the following analytical process:

1. Collect historical payroll records
2. Clean and organize the data in Microsoft Excel
3. Remove sensitive and personally identifiable information
4. Create time-based fields such as year, month, quarter, and week
5. Add role information to account for the October 2025 transition from Food & Beverage to Merchandise
6. Use SQL to summarize and compare historical trends
7. Analyze seasonal patterns and year-over-year changes
8. Build visualizations and forecasts in Tableau
9. Identify potential high- and low-activity periods
10. Explore when additional work opportunities may be more likely
11. Develop business insights and recommendations

## Planned Tableau Analysis

The Tableau dashboard will focus on:

- Gross pay trends over time
- Monthly and seasonal patterns
- Year-over-year comparisons
- High-activity vs. low-activity periods
- Food & Beverage vs. Merchandise trends
- Forecasted future activity
- Potential periods of increased shift availability
- (added) Relationship between weather and activity.
- (added) An overall analysis 

## SQL Analysis

SQL will be used to summarize and compare historical payroll activity, including:

- Average gross pay by year
- Average gross pay by month
- Quarterly trends
- Year-over-year comparisons
- Highest and lowest activity periods
- Trends by role / department

## Analysis Workflow Diagram

A Lucidchart workflow will be used to document the data-to-decision process:

Personal Payroll Records
→ Data Cleaning in Excel
→ Data Preparation
→ SQL Analysis
→ Trend & Seasonality Analysis
→ Tableau Visualization
→ High vs. Low Payroll Activity Identification
→ Potential Shift Availability Insights

## Key Findings

This section will be completed after the Tableau and SQL analysis is finalized.

Potential findings will focus on:

- Recurring high-activity periods
- Recurring low-activity periods
- Seasonal patterns
- Year-over-year changes
- Differences between Food & Beverage and Merchandise
- Potential future periods of increased workforce activity

## Business Recommendations

This section will be completed after the analysis is finalized.

Recommendations may explore how historical workforce patterns could be combined with additional operational data, such as attendance, weather, holidays, special events, and park hours, to improve forecasting of staffing demand.

The analysis may also help identify periods when Cast Members seeking additional hours could be more likely to find available shifts.

## Disclaimer

This is an independent portfolio project based on my personal historical payroll data.

It does not represent official Walt Disney World attendance, labor, scheduling, staffing, financial, or operational data.

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------


## Key Findings, Overall Analysis & Recommendations

### 1. When do historical work patterns suggest higher and lower activity?

Payroll activity was highest during late spring and early summer.

- June: approximately $838
- May: approximately $717
- February: approximately $425
- October: approximately $481

Quarterly results showed a similar pattern, with Q2 (April–June) as the strongest period and Q1 (January–March) as the weakest.

---

### 2. Are there seasonal patterns that repeat from year to year?

Some seasonal patterns appeared across multiple years, although they were not perfectly consistent.

June generally showed stronger payroll activity, especially from 2023–2025, while February was weaker in earlier years. May also showed higher activity in 2024 and 2025.

Overall, the data suggests some recurring seasonality, but the patterns are too inconsistent to conclude that seasonality alone drives payroll activity.

---

### 3. Which months or periods consistently show higher work/payroll activity?

The three months with the highest average gross pay were:

1. June — approximately $838
2. May — approximately $717
3. December — approximately $648

Q2 (April–June) was also the strongest quarter overall.

December should be interpreted carefully because it included off-cycle payments related to pay raises, which may have increased the monthly average.

---

### 4. Can historical trends help estimate future busy and slow periods?

Historical trends can provide a starting point for estimating higher- and lower-activity periods.

Based on this dataset:

- May and June may be worth watching for higher activity.
- February and portions of the fall may indicate lower activity.

However, without additional operational data, nothing can be considered concrete or guaranteed.

A stronger forecast would require additional information such as park attendance, scheduled labor hours, holidays, special events, park hours, weather, and department-level staffing needs.

For this reason, these payroll trends are best used as an early indicator rather than a definitive forecast of future Walt Disney World activity.

---

### 5. Do higher-activity periods appear to align with greater work opportunities?

Higher gross pay may reflect periods when I worked more hours or had greater access to work opportunities, but this cannot be confirmed without actual shift availability or staffing-demand data.

Average gross pay was approximately:

- Quick Service: $582
- Merchandise HOH: $652

Based on my personal work experience, HOH Merchandise shifts are generally longer and overtime opportunities are more common, which may help explain the increase after my October 2025 transition.

Because the Merchandise portion of the dataset covers a much shorter period, this should not be interpreted as proof that Merchandise always provides more hours.

---

## Weather and Payroll Activity

The Tableau analysis also explored the relationship between weather patterns and payroll activity.

Some higher-payroll periods appeared during the warmer and wetter portions of the year, but these months also overlap with summer travel and other seasonal factors.

Because weather was analyzed alongside seasonality rather than isolated as an independent variable, the analysis does not prove that weather directly causes higher or lower payroll activity.

More detailed daily weather, attendance, scheduling, and staffing data would be needed to determine whether a meaningful relationship exists.

---

## Overall Interpretation

The strongest pattern in the analysis was increased payroll activity during late spring and early summer.

One possible explanation is the school calendar. By May and June, more students and families are entering summer break, which may contribute to increased tourism and activity in Central Florida.

The lower activity seen around August and September may also relate to the beginning of the school year, when family travel may decrease.

November may be influenced by Thanksgiving and family travel patterns.

October is also unique. Although Walt Disney World offers Halloween events, Universal Orlando is a major competitor for Halloween tourism and entertainment, which may influence where visitors spend their time during that season.

These explanations are based on the patterns in the data and my personal experience working in the Orlando theme park environment.

The payroll dataset alone cannot prove that these factors caused the observed patterns.

---

## Recommendations

Future analysis should combine payroll trends with additional data such as:

- Park attendance and tourism levels
- Actual staffing and shift availability
- Scheduled labor hours and overtime opportunities
- School calendars and major holidays
- Disney and competitor special events
- Park operating hours
- Historical weather conditions
- Department-level staffing demand

Combining these variables would make it possible to test the explanations identified in this project and build a stronger forecasting model for workforce demand and potential shift availability.

### Final Takeaway

Historical payroll data can reveal useful seasonal patterns and generate business hypotheses, but additional operational data would be necessary before making concrete staffing or workforce-demand predictions.



## AI Assistance & Transparency

AI tools were used as a support resource during this project.

AI assistance was used to help:

- Convert information from individual paystubs into a structured Excel dataset
- Transform the cleaned dataset into SQL-ready schema and INSERT statements
- Organize and refine written explanations for clarity and conciseness

The analysis decisions, interpretation of results, Tableau visualizations, SQL queries, business conclusions, and final project direction were completed and reviewed by me.

AI was used to improve efficiency and presentation, not to replace the analytical process.
