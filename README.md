# Customer Spending Analysis

Analyses Adobo Bank's (not an actual bank) credit card transactions from 2020 and 2021 to understand why customer spending dropped in 2021.

### What the code does

### 1. Prepares the data
- Loads the cleaned transaction data from `Adobo Bank Data/cc_clean.csv`
- Converts `trans_datetime` to a date format and extracts the **year** and **month**
- Sets the months in calendar order so charts run January to December
- Groups each transaction by **urbanisation level** based on city population:
  - Rural: under 50,000
  - Suburban: 50,000 to under 200,000
  - Urban: 200,000 and above

### 2. Filters the data
Narrows the data to a chosen year, set of months and urbanisation levels. These values can be changed to explore different parts of the data.

### 3. Calculates key metrics
Total transactions, total and average transaction value, number of unique users, and the most common spending category.

### 4. Analyses transactions
- Monthly number of transactions (line chart)
- Top 10 spending categories (bar chart)
- Share of transactions by urbanisation level, 2020 vs 2021 (stacked bar chart)

### 5. Analyses customer spending
- Average transaction amount per account, 2020 vs 2021 (box plot)
- Percentage change in transactions per account and average amount per transaction (bar chart)
- Account and category pairs with the biggest increase in average spend (bar chart)

### 6. Summarises the findings
- Transactions per account fell **13.6%** while the average amount per transaction rose **3.48%**, suggesting a small group of high-value customers kept spending up.
- Recommends **customer segmentation** (high-value, mid-tier and at-risk spenders) to improve retention and recover revenue.

## Tools used
Python, Jupyter Notebook, pandas, NumPy, Matplotlib, Seaborn

---
### Working Streamlit Dashboard
https://sprint1capstone.streamlit.app/
