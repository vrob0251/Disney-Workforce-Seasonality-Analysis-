# Walt Disney World Workforce Seasonality & Demand Analysis

## Project Overview

This project analyzes several years of my personal Walt Disney World payroll history to identify recurring busy and slow periods and explore whether historical work patterns can help indicate potential future workforce activity.

Because I do not have access to internal Disney attendance, staffing, scheduling, sales, or labor-demand data as a Cast Member, I used my personal payroll records as an accessible proxy for workforce activity.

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
- Payroll Type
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

Higher payroll does not necessarily mean that Walt Disney World was busier. Payroll may also be affected by factors such as personal availability, time off, overtime, pay increases, special payments, and changes in work assignment.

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
→ Tableau Dashboard  
→ Busy vs. Slow Period Identification  
→ Forecast Future Activity  
→ Estimate Potential Shift Availability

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
