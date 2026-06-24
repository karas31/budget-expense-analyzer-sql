\# Budget \& Expense Analyzer with SQL



An interactive Streamlit dashboard that helps users upload transaction data, automatically save it into a SQLite database, analyze spending patterns with SQL queries, view financial charts, and export a professional Excel report.



\## Live App

https://budget-expense-analyzer-sql-xnqmgxa7nckddabcjkekrt.streamlit.app/.



\## Project Overview



This project was built to demonstrate practical finance, data analysis, SQL, and reporting skills. Users can upload a CSV file of transactions, and the app automatically cleans the data, stores it in a SQLite database, and generates dashboard insights.



\## Features



\* Upload transaction CSV files

\* Automatically clean and save transactions into SQLite

\* View financial summary metrics

\* Analyze income, expenses, net savings, and savings rate

\* Review SQL queries directly inside the app

\* Analyze spending by category

\* View monthly income vs expenses trends

\* View daily expense trends

\* Export a professional Excel report with multiple sheets and charts



\## Tools Used



\* Python

\* Streamlit

\* Pandas

\* SQLite

\* SQL

\* Plotly

\* OpenPyXL



\## Dashboard Sections



\### Upload



Users can upload a CSV file containing transaction data. The app automatically cleans the file and saves the records into a SQLite database.



\### Dashboard



Shows high-level financial metrics, including total income, total expenses, net savings, and savings rate.



\### SQL Analysis



Displays SQL queries and results for income, expenses, and top spending activity.



\### Categories



Shows spending grouped by category with a visual chart.



\### Trends



Shows monthly income vs expenses, monthly net savings, and daily expense trends.



\### Export



Generates a professional Excel report with formatted sheets, summary metrics, and native Excel charts.



\## Required CSV Format



The uploaded CSV should contain the following columns:



```csv

Date,Description,Amount,Category

```



Example:



```csv

2024-01-01,Paycheck,3200,Income

2024-01-03,Rent Payment,-1450,Housing

2024-01-05,Grocery Store,-185.42,Food

```



Positive amounts are treated as income. Negative amounts are treated as expenses.



\## Example SQL Queries Used



```sql

SELECT SUM(amount) AS total\_income

FROM transactions

WHERE transaction\_type = 'Income';

```



```sql

SELECT category, SUM(amount) AS total\_spent

FROM transactions

WHERE transaction\_type = 'Expense'

GROUP BY category

ORDER BY total\_spent DESC;

```



```sql

SELECT 

&#x20;   month,

&#x20;   SUM(CASE WHEN transaction\_type = 'Income' THEN amount ELSE 0 END) AS income,

&#x20;   SUM(CASE WHEN transaction\_type = 'Expense' THEN amount ELSE 0 END) AS expenses

FROM transactions

GROUP BY month

ORDER BY month;

```



\## How to Run Locally



```bash

pip install -r requirements.txt

streamlit run app.py

```



\## Project Purpose



This project was created as a portfolio project for finance, data analyst, and business analyst roles. It demonstrates data cleaning, SQL database usage, dashboard design, financial analysis, and Excel reporting automation.



