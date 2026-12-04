# banking-customer-transaction-analytics
Interactive Power BI dashboard analysing banking customers, transactions and branch profitability (Power Query, DAX)

An interactive 3-page Power BI dashboard that brings banking customer, transaction and branch data into one view, so decision-makers can see who is active, how money moves, and which branches earn or lose money.

Author: Snehil Mathews Sajan | Data Analytics
Tools: Power BI, Power Query, DAX

Business problem

Customer, branch and transaction records sit in separate files. Management cannot easily see which customers are active, how transactions and investments behave over time, or which branches are profitable.

Objectives
Clean and model three source tables into one data model
Monitor customers, transactions, balances and investments
Measure branch revenue, expenses, profit and margin
Highlight top and bottom performing branches and customer segments
Dataset

Three CSV files taken from Kaggle:

Table	Rows	Role	Key columns
bank_data	1,000	Branch dimension	Branch_ID, City, Region, Firm_Revenue, Expenses
customer_data	10,000	Customer dimension	Customer_ID, Age, Customer_Type, Branch_ID
transaction_data	10,000	Fact table	Transaction_ID, Customer_ID, Transaction_Date, Transaction_Amount, Total_Balance, Investment_Amount, Investment_Type

Transactions run from 21 Mar 2022 to 20 Mar 2025, across 6 cities and 4 regions. A Calendar table was added in DAX.

Data cleaning (Power Query)
Issue	Treatment
Extra spaces and hidden characters in text columns	Transform > Format > Trim and Clean
500 missing Age values	Replaced with the median (49)
50 missing Firm_Revenue values	Replaced with the mean (514,074)
500 empty Customer_Type and City values	Replaced with "Unknown"
500 Transaction_Amount values beyond 2 decimals	Rounded to 2 decimals
Transaction_Date stored as text	Converted to Date
Profit_Margin inconsistent	Removed and rebuilt as a DAX measure (a margin is a ratio, so it must be recalculated for whatever is selected)
Bank_Name had a single value	Removed
Duplicate IDs and orphan keys	Checked; none found
Data model
bank_data --(1:many)--> customer_data --(1:many)--> transaction_data <--(many:1)-- Calendar
Snowflake-style model: the branch dimension reaches the fact table through customers
All relationships are many-to-one with single-direction filters
Calendar is marked as the date table
Key DAX
DAX
Active Customers = CALCULATE(DISTINCTCOUNT(transaction_data[Customer_ID]))

Inactive Customers = [Total Customers] - [Active Customers]

Profit Margin % = DIVIDE([Profit], [Total Revenue])

Loss-Making Branches =
COUNTROWS(FILTER(bank_data, bank_data[Expenses] > bank_data[Firm_Revenue]))

Age_Group =
SWITCH(TRUE(),
    customer_data[Age] < 25, "18-24",
    customer_data[Age] < 35, "25-34",
    customer_data[Age] < 50, "35-49",
    customer_data[Age] < 65, "50-64",
    "65+")

Other measures include Total Transaction Amount, Average Transaction Amount, Total Investment, MoM Growth %, and a Top-N branch ranking driven by a parameter.

Dashboard pages
1. Overview

KPI cards (customers, transaction amount, investment, balance, active and inactive customers), a monthly trend line and an account-type split. The slicer panel is hidden using bookmarks.

Overview

2. Customers & Transactions

Investment by type, active vs inactive customers, an engagement funnel, customers by age group and customer type (treemap), and average transaction amount by account type.

Customers and Transactions

3. Branch Performance

Profit by city (waterfall), revenue vs profit by branch (scatter), a Top-N branch table, a Decomposition Tree (Region, then City) and a ribbon chart of transaction amount by year and region.

Branch Performance

Power BI features used

Bookmarks, slicers, page navigation buttons, a Top Value parameter, dynamic scatter title and colours, Decomposition Tree, cross-filtering and drill-down.

Key insights
63.35% of customers are active (6,335 of 10,000); 3,665 are inactive
62.9% of active customers invest above the average
Transaction value grew from 8.24M (2023) to 8.76M (2024), up 6.4%
Total profit is 248.7M at a 48.4% margin, but 229 branches (22.9%) run at a loss
The three weakest branches are all in the West region, which also has the most loss-making branches (61)
