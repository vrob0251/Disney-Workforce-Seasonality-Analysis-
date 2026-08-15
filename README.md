# Walt Disney World Workforce Seasonality and Demand Analysis

## Project Overview

This project examines several years of historical work patterns to identify recurring periods of higher and lower payroll activity. The published dataset was modeled on real paystubs from Walt Disney World Food and Beverage and Merchandise roles. Exact pay amounts were replaced with randomized values, and identifying details were removed for privacy. The dataset does not represent any employee's actual compensation.

Internal Disney attendance, sales, staffing, scheduling, and labor demand data were not available for this project. A privacy adjusted payroll dataset was used as an accessible way to practice trend and seasonality analysis.

The analysis compares monthly, quarterly, and yearly trends and considers whether periods of higher payroll activity may be connected to greater work opportunities. These relationships are treated as possibilities rather than confirmed measures of Disney business activity.

## Objective

This project aims to:

- Identify recurring periods of higher and lower payroll activity
- Compare monthly, quarterly, seasonal, and yearly trends
- Examine differences between Food and Beverage and Merchandise roles
- Explore possible future periods of higher and lower activity
- Consider when additional work opportunities may be more likely

## Business Questions

- When do historical work patterns show higher and lower activity?
- Do any seasonal patterns repeat across multiple years?
- Which months and quarters show the highest payroll activity?
- Can past patterns help estimate future periods of higher or lower activity?
- Does higher payroll activity appear to align with greater work opportunities?

## Tools Used

- Microsoft Excel
- SQL through DB Fiddle
- Tableau
- Lucidchart
- GitHub

## Dataset

The dataset contains 215 records modeled on real paystubs from 2022 to 2026. Dates, role categories, and general work patterns were retained for the analysis. AI was used to generate randomized replacement values for the exact pay amounts, and identifying details were removed before publication.

The replacement values were created within a controlled range to support trend, seasonality, and role comparisons without displaying actual compensation. They should not be interpreted as an accurate record of any employee's pay.

Fields used in the analysis include:

- Record ID
- Pay date
- Year
- Month
- Quarter
- Week
- Period start
- Period end
- Randomized payroll value
- Role or department

## Data Availability and Limitations

This project does not use internal Disney data that would normally be needed to measure business or workforce demand. Unavailable information includes:

- Park attendance
- Sales volume
- Labor forecasts
- Staffing demand
- Scheduling data
- Shift availability
- Scheduled labor hours

The dataset can be used to practice comparing work and payroll patterns, but higher activity does not mean Walt Disney World was busier. The source patterns may also have been affected by availability, time off, overtime, pay changes, special payments, and differences between roles.

The dataset includes a transition from Food and Beverage to Merchandise in October 2025. These roles may differ in shift length, scheduling patterns, staffing needs, and overtime availability. Changes after October 2025 may therefore reflect the role transition rather than a change in overall Disney business activity.

Because the published pay amounts were randomized for privacy, the results should be treated as an illustrative portfolio analysis. They should not be used to estimate actual employee compensation or make claims about Disney workforce demand.

The project identifies trends and possible relationships. It does not claim that payroll activity directly represents official Disney attendance, staffing, scheduling, or operational demand.

## Analysis Workflow

The project followed this process:

1. Collected historical paystub information
2. Removed identifying and sensitive information
3. Replaced exact pay amounts with randomized values for privacy
4. Organized the data in Microsoft Excel
5. Created fields for year, month, quarter, and week
6. Added role information to account for the October 2025 transition
7. Used SQL to summarize and compare historical patterns
8. Examined monthly, quarterly, seasonal, and yearly changes
9. Built Tableau charts and forecasts
10. Compared higher and lower activity periods
11. Developed findings, limitations, and recommendations

## Tableau Analysis

The Tableau dashboard examines:

- Randomized payroll values over time
- Monthly and seasonal patterns
- Yearly comparisons
- Higher and lower activity periods
- Food and Beverage and Merchandise trends
- Forecasted activity
- Possible periods of increased work opportunities
- Weather patterns alongside payroll activity
- Overall findings and limitations

## SQL Analysis

SQL was used to compare:

- Average randomized payroll value by year
- Average randomized payroll value by month
- Quarterly patterns
- Yearly changes
- Highest and lowest activity periods
- Results by role or department

## Analysis Workflow Diagram

The Lucidchart workflow documents the following process:

Historical Paystub Information

Randomized and Deidentified Dataset

Data Cleaning in Excel

SQL Analysis

Trend and Seasonality Analysis

Tableau Visualization

Higher and Lower Activity Comparison

Possible Work Opportunity Findings

## Key Findings, Overall Analysis, and Recommendations

### 1. When do historical work patterns show higher and lower activity?

Payroll activity was highest during late spring and early summer.

The published dataset showed the following average monthly values:

- June: approximately $838
- May: approximately $717
- February: approximately $425
- October: approximately $481

Quarterly results followed a similar pattern. The second quarter, covering April through June, showed the highest activity. The first quarter, covering January through March, showed the lowest.

These figures come from the randomized public dataset and do not represent actual employee compensation.

### 2. Do seasonal patterns repeat from year to year?

Some patterns appeared across multiple years, but they were not fully consistent.

June generally showed stronger payroll activity from 2023 through 2025. February was weaker in earlier years, while May showed higher activity in 2024 and 2025.

The results suggest some seasonality, but the pattern is not consistent enough to conclude that the season alone explains changes in payroll activity.

### 3. Which months and quarters show the highest activity?

The three months with the highest average values in the published dataset were:

1. June at approximately $838
2. May at approximately $717
3. December at approximately $648

The second quarter was the strongest quarter overall.

December should be interpreted carefully because the source records included payments outside the usual payroll cycle that were connected to pay changes. Those payments may have raised the monthly average.

All published amounts were randomized for privacy and should only be used to compare patterns within the project.

### 4. Can historical trends help estimate future activity?

Past patterns can provide a starting point for identifying periods that may show higher or lower activity.

Based on this dataset:

- May and June may be worth monitoring for higher activity
- February and parts of the fall may show lower activity

These results are not guaranteed forecasts. A stronger forecast would require park attendance, scheduled labor hours, holidays, special events, operating hours, weather, and staffing information by department.

The payroll patterns should therefore be treated as early indicators rather than confirmed predictions of future Disney activity.

### 5. Does higher activity appear to align with greater work opportunities?

Higher payroll values may reflect longer hours or greater access to work opportunities, but this cannot be confirmed without shift availability, scheduled hours, or staffing demand data.

Average values in the randomized dataset were approximately:

- Quick Service: $582
- Merchandise Heart of House: $652

The source work patterns suggest that Merchandise Heart of House shifts may be longer and may offer more overtime opportunities. This could help explain the increase after the October 2025 role transition.

The Merchandise records cover a much shorter period than the Quick Service records. The comparison does not prove that Merchandise always provides more hours or higher pay.

## Weather and Payroll Activity

The Tableau analysis also compared weather patterns with payroll activity.

Some higher activity periods appeared during warmer and wetter parts of the year. However, those months also overlap with summer travel, school breaks, and other seasonal factors.

Weather was reviewed alongside seasonality rather than tested as an independent cause. The analysis does not show that weather directly caused higher or lower payroll activity.

Daily weather, attendance, scheduling, and staffing data would be needed to test whether a meaningful relationship exists.

## Overall Interpretation

The clearest pattern was higher payroll activity during late spring and early summer.

One possible explanation is the school calendar. May and June mark the beginning of summer break for many students and families, which may contribute to increased Central Florida tourism. Lower activity around August and September may be related to the start of the school year and a decline in family travel.

Holiday travel may influence November, while October includes competing seasonal events throughout the Orlando area. These explanations are reasonable possibilities, but the dataset does not prove that they caused the observed changes.

The findings are best understood as business questions that could be tested with better operational data.

## Recommendations

Future analysis should combine the payroll patterns with:

- Park attendance and tourism levels
- Actual staffing and shift availability
- Scheduled labor hours and overtime opportunities
- School calendars and major holidays
- Disney and competitor events
- Park operating hours
- Historical weather conditions
- Staffing demand by department

Adding these sources would allow the seasonal explanations to be tested more directly and could support a stronger workforce demand forecast.

## Final Takeaway

This project shows how Excel, SQL, Tableau, and basic statistical analysis can be used together to clean data, compare time periods, build visualizations, and explain business findings. The randomized payroll values made it possible to demonstrate the full analysis process without publishing actual compensation.

The results are useful as an example of trend and seasonality analysis, but they are not evidence of Disney attendance, staffing demand, or future shift availability. A reliable workforce forecast would require official attendance, scheduling, labor, and operating data.

The main value of the project is the analytical process: defining business questions, preparing imperfect data, testing possible explanations, recognizing limitations, and identifying the information needed for a better decision.

## Disclaimer

This is an independent portfolio project using a privacy adjusted dataset modeled on real historical paystubs. AI was used to replace exact pay amounts with randomized values, and identifying details were removed before publication. The published values do not represent any employee's actual compensation.

Dates, role categories, and general work patterns were retained only to support the project structure. Because the payroll values were randomized, the findings are illustrative and should not be used to evaluate actual pay, employee performance, Disney business activity, or workforce demand.

The project does not contain or represent official Walt Disney World attendance, sales, financial, staffing, scheduling, labor demand, or operational data. Walt Disney World did not provide the dataset, sponsor the project, or approve the analysis. All company names are used only to describe the project context.

## AI Assistance and Transparency

AI tools were used to support parts of the project, including:

- Organizing information from individual paystubs into a structured Excel dataset
- Generating randomized replacement values for exact pay amounts before publication
- Removing or replacing information that could identify an individual employee
- Converting the cleaned data into a SQL ready structure and insert statements
- Improving written explanations for clarity and organization

The randomized values were created for privacy and do not represent actual compensation. Dates, role categories, and the general structure of the dataset were retained so the project could still demonstrate data cleaning, SQL analysis, Tableau visualization, and business communication.

The SQL queries, Tableau dashboard, analysis decisions, interpretation of results, business conclusions, and final project direction were completed and reviewed by the project author.

AI supported data preparation, privacy protection, and writing. It did not replace the analysis or decision making process.
