# Sales-Performance-Analysis-Dashboard
<img width="1000" height="300" alt="Jada_Bottling" src="https://github.com/user-attachments/assets/fbac7bb5-b21e-47be-9b6d-2a715d46ba34" />

The analysis focuses on evaluating sales trends, customer distribution, and fiscal year performance to support business decision-making.

## Project Overview

Sometimes, the best projects are the ones that challenge you, and this was one of them.

I worked on a real-world sales dataset, the kind that’s messy, complex, and nothing like the clean data you get in tutorials. The dataset had monthly sheets, inconsistent column names, and negative values, basically, every data analyst’s dream and nightmare rolled into one! 

But instead of giving up, I decided to tame the chaos and transform it into something meaningful, a dynamic Power BI dashboard that helps business teams track sales performance, customer growth, and retention across an entire fiscal year (March–February).

## Objective

The goal was simple:
Take the raw sales data and turn it into a dashboard that tells a clear business story.

To achieve that, I focused on:

- Analyzing monthly sales trends and fiscal year performance
- Tracking customer acquisition and churn
- Identifying top customers and growth opportunities
- Building clean, reliable DAX measures to support decision-making
- Build an interactive Power BI dashboard that helps stakeholders monitor business performance in real time.

## Data Preparation

Each month’s data was on a different sheet, from March 2020 to February 2021.

Here’s what I did:

- Standardized column names (one sheet had “9Ltr” instead of “Volume 9Ltr”. I fixed it)
- Created a Date column for each sheet (e.g., 01/03/2020 for March 2020)
- Appended all 12 sheets into one clean table
- Built a fiscal-year-aligned Date Table in Power BI
- Handled negative values carefully instead of deleting them (since they might represent returns, discounts, or adjustments)

At the end of these, there were no duplicates, no blanks, just clean, structured data ready for analysis.


## DAX Measures & Analysis

I developed several measures to bring the insights to life, including:

- Total Net Sales
- Total Volume (9Ltr)
- Distinct Customers
- Customer Gain / Loss month-to-month
- Net Sales Variance (Month-on-Month)
- Average Revenue per Customer
- etc

I even reworked some DAX to make it more intuitive, ensuring I understood every function and logic line, because clarity matters more than complexity.

## Key Insights

✨ Steady Customer Growth: The business recorded a consistent increase in active customers month after month.

📈 Fiscal Year Sales Trend: Clear growth momentum from Q2 to Q4, showing a strong year-end performance.

💰 Top 5 Customers: Accounted for a significant share of total sales — vital for retention strategies.

🚨 Customer Churn: Identified drop-offs that could indicate lost engagement or competition effects.

## The Dashboard

Built in Power BI, this dashboard tells the full story:

- KPI Cards: Total Sales, Volume Sold, Avg. Bottle Cost, and Customer Count
- Month-on-Month Sales & Customer Trends
- Fiscal Year Sales Performance (March–February)
- Top Customers by Revenue
- Customer Gain/Loss Visualization

<img width="510" height="287" alt="Jada Sales 1" src="https://github.com/user-attachments/assets/f46c1f7b-2944-479c-bcb8-3b294b214103" />

## Tool
s & Skills Used

- Power BI: Dashboard design, modelling, and DAX
- Excel: Initial data cleaning and consolidation
- DAX (Data Analysis Expressions): Custom calculations
- ERP Data Source: Real business transaction data

## What I Learned

- Real-world data is rarely perfect, and that’s where true analysis begins.
- Fiscal year alignment can completely change how trends appear.
- Building a strong Date Table makes or breaks your DAX accuracy.
- Every visualization should answer a business question, not just look good.

## Final Thoughts

This project reinforced something I deeply believe in:

“Data isn’t powerful because it’s big. It’s powerful because it tells a story.”

From cleaning messy sales data to designing a boardroom-ready dashboard, this analysis reminded me why I love what I do, turning data into clarity, strategy, and action.
