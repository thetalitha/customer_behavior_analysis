# Customer Shopping Behavior Analysis

[Bahasa Indonesia](README_ID.md)
 
## Overview
 
An end-to-end analysis of 3,900 customer purchases using Python, PostgreSQL and Power BI. The goal is to understand who buys, what they buy, and how discounts and subscriptions relate to their spending.
 
## Dataset
 
| Item | Details |
|---|---|
| File | `customer_shopping_behavior.csv` |
| Size | 3,900 records |
| Key fields | Age, gender, item, category, purchase amount (USD), review rating, subscription status, shipping type, discount, previous purchases, purchase frequency |
 
## Tools
 
- **Python** (pandas, SQLAlchemy, psycopg2): EDA, cleaning and loading data
- **PostgreSQL**: business analysis with SQL
- **Power BI**: interactive dashboard
- **Report and PowerPoint**: communicating the findings
 
## Steps
 
1. **Load and explore:** Checked data types, summary statistics and missing values.
2. **Clean:**
   - Filled missing review ratings with the median of each category.
   - Renamed columns to snake_case.
   - Dropped `promo_code_used`, which duplicated `discount_applied`.
3. **Engineer features:** Created `age_group` (age quartiles) and `purchase_frequency_days`.
4. **Load to PostgreSQL:** Wrote the cleaned data to the `customer` table.
5. **Analyze with SQL:** Answered 10 business questions on revenue, products, discounts, shipping, subscriptions and customer segments, using aggregations, subqueries, CTEs and window functions.
6. **Visualize and present:** Built a Power BI dashboard, then summarized the findings in a report and slide deck.
 
## Dashboard
 
![Dashboard preview](dashboard_overview.png)
 
- **KPIs:** number of customers, average purchase amount, average review rating
- **Charts:** customers by subscription status; revenue and customer count by category and age group
- **Filters:** subscription status, gender, category, shipping type
 
## Results
 
| Metric | Value |
|---|---|
| Total revenue | $233,081 |
| Average purchase | $59.76 |
| Average review rating | 3.75 |
 
**Key insights**
 
- **Gender:** Male customers generated 67.7% of revenue, driven by volume (2,652 vs. 1,248 purchases). Average spend was similar.
- **Category:** Clothing led with $104,264 (44.7% of revenue), followed by Accessories with $74,200.
- **Subscriptions:** Only 27% of customers subscribe, and they do not spend more per purchase ($59.49 vs. $59.87).
- **Loyalty:** 80% of customers are "Loyal" (more than 10 previous purchases); only 83 are "New".
- **Repeat buyers:** 27.6% of those with more than 5 previous purchases subscribe, almost the same as the overall rate.
- **Ratings:** Gloves (3.86), Sandals (3.84) and Boots (3.82) were the highest rated products.
- **Discounts:** Hat (50%), Sneakers (49.7%) and Coat (49.1%) had the highest share of discounted purchases.
 
**Recommendations**
 
- Give loyal non-subscribers a clearer reason to subscribe, such as exclusive benefits.
- Review discounts on heavily discounted products to protect margins.
- Focus on acquiring new customers, a very small segment in this data.
 
## Project Files
 
| File | Description |
|---|---|
| `analysis.ipynb` | EDA, cleaning and PostgreSQL loading |
| `cust_behavior_analyst.sql` | SQL queries for the 10 business questions |
| `customer_behavior_dashboard.pbix` | Power BI dashboard |
 
## How to Run
 
**Prerequisites:** Python 3, Jupyter, PostgreSQL and Power BI Desktop (Windows).
 
1. Clone the repository and place `customer_shopping_behavior.csv` in the project folder.
2. Install the libraries:
   ```bash
   pip install pandas sqlalchemy psycopg2-binary jupyter
   ```
3. Create a PostgreSQL database named `customer_behavior`.
4. Open `analysis.ipynb`, set your own username, password and port, then run all cells.
5. Run `cust_behavior_analyst.sql` in pgAdmin.
6. Open `customer_behavior_dashboard.pbix` in Power BI Desktop. Update the data source settings if needed, then click **Refresh**.

## Acknowledgements
 
I built this as a learning project by following [Amlan Mohanty's YouTube tutorial](https://youtu.be/5PrZvPeUw60).

## Author
 
**Nadia Talitha**
[LinkedIn](www.linkedin.com/in/nadia-talitha-6104nt) · [GitHub](https://github.com/thetalitha)
 
