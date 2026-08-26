# Credit Card & Cash Flow Forecasting Engine

An Excel-based 12-month forecasting model designed to help users estimate upcoming credit card bills, determine which paycheck should cover each bill, and plan ahead for their financial obligations.

## Project Demo

[▶ Watch the Project Demo](https://drive.google.com/file/d/1Revyt3e3YBEECcu5kElI1DXqvkO5XGWb/view?usp=sharing)

## Dashboard Preview

<img width="1873" height="733" alt="Credit_Card_Cash_Flow_ Dashboard png" src="https://github.com/user-attachments/assets/2d2fda9a-5fe4-41bc-8774-ec9d9941f537" />


## Project Overview

I created this project to solve a common problem with credit card planning: knowing how much an upcoming credit card bill may be and which paycheck should be used to cover it.

The model uses recurring expenses, draft dates, credit card billing cycles, payment due dates, and paycheck timing to create an automated 12-month forecast.

In addition to credit card bill forecasting, the model provides cash flow analysis, available cash calculations, credit utilization monitoring, and suggested cash allocation.

## How It Works

January serves as the main setup month. The gray cells identify the areas where users can enter or customize their financial information.

Users can enter:

- Recurring expense names
- Expense amounts
- Expense draft dates
- Payment methods
- Biweekly paycheck amount
- Paycheck dates
- Custom credit card names
- Credit limits
- Billing cycle dates
- Credit card payment due dates

After the initial setup, the information automatically carries forward through February–December to create a 12-month forecast.

Future biweekly paycheck dates are automatically calculated based on the user's initial paycheck date, and remaining money from one paycheck is carried into the next pay period.

## Credit Card Bill Forecasting

The main feature of the model is its credit card bill forecasting logic.

The model uses the selected credit card, expense draft date, and billing cycle to determine which expenses belong to each credit card bill.

It then calculates the projected bill for each card and uses the payment due date and paycheck schedule to determine which paycheck should cover that bill.

**Expense → Credit Card → Draft Date → Billing Cycle → Projected Bill → Due Date → Paycheck**

## Additional Financial Analysis

The model also includes:

- Monthly income and expense analysis
- Available cash calculations
- Overall credit utilization monitoring
- Adjustable allocation of available cash between savings, investing, and extra debt payments
- Automatic rollover of remaining money between paychecks

## Annual Forecast Dashboard

The Annual Forecast Dashboard brings the full 12-month forecast together in one view.

### KPIs

- Annual Net Income
- Annual Expenses
- Available Cash
- Total Projected Credit Card Bills

### Visualizations

- Monthly Cash Flow Analysis
- Overall Credit Utilization Trend
- Monthly Credit Card Payment Forecast

### Forecast Insights

The dashboard automatically identifies:

- Highest Expense Month
- Highest Available Cash Month
- Peak Credit Utilization
- Utilization Threshold Status

## Workbook Structure

**START HERE** — Instructions and model overview

**JANUARY** — Main setup and user input sheet

**FEBRUARY–DECEMBER** — Automated monthly forecasts

**ANNUAL DASHBOARD** — Annual KPIs, visualizations, and forecast insights

**DASHBOARD DATA CALCULATIONS** — Hidden calculation layer supporting the dashboard

## Excel Skills Demonstrated

- Financial forecasting
- SUMIFS
- IF statements
- INDEX/MATCH
- Date-based calculations
- Cross-sheet references
- Conditional logic
- Credit utilization calculations
- Dynamic calculations
- KPI development
- Data visualization
- Conditional formatting
- Worksheet protection
- Dashboard development

## How to Use

1. Download the Excel workbook.
2. Open the **START HERE** worksheet.
3. Navigate to **JANUARY**.
4. Enter financial information in the designated gray input cells.
5. Review the automatically generated monthly forecasts.
6. Open the **ANNUAL DASHBOARD** to review the full-year analysis.

## Project File

[Download the Excel Forecasting Model](https://1drv.ms/x/c/905555afe6ab9ad5/IQDzn1ayWrZAQ7WkEUdsRsKCAS0FJnR4lgENmE0AHFJ_d7s?e=OVET3n)

## Tools Used

Microsoft Excel

## Disclaimer

This project uses sample financial data and was created for portfolio and analytical demonstration purposes. Forecast results depend on user-defined assumptions and are not financial advice.
