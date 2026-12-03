# 🛍️ Customer Shopping Behavior Analysis

End-to-end data analysis of **3,900 retail purchases**: data cleaning and feature engineering in **Python**, business analysis in **PostgreSQL**, and an interactive **Power BI** dashboard.

## 📌 Project Overview

The goal is to uncover insights into spending patterns, customer segments, product preferences and subscription behavior to guide strategic business decisions.

| Stage | Tool | What was done |
|---|---|---|
| 1. Exploration & cleaning | Python (pandas) | Loaded, inspected, cleaned and enriched the data |
| 2. Business analysis | PostgreSQL | Answered 10 business questions with SQL |
| 3. Visualization | Power BI | Built an interactive one-page dashboard |

## 📂 Repository Structure

```
.
├── customer_shopping_behavior.csv      # Raw dataset
├── Customer_Shopping_behavior.ipynb    # Python EDA and PostgreSQL load
├── sql/                                # SQL queries for the 10 business questions
├── Customer_Behavior.pbix              # Power BI dashboard
├── images/
│   └── dashboard.png                   # Dashboard screenshot
└── README.md
```

## 📊 Dataset

- **Rows:** 3,900  |  **Columns:** 18 (19 after cleaning and feature engineering)
- **Customer demographics:** Age, Gender, Location, Subscription Status
- **Purchase details:** Item Purchased, Category, Purchase Amount (USD), Season, Size, Color
- **Shopping behavior:** Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type, Payment Method
- **Missing data:** 37 values in the `Review Rating` column

## 🐍 Python: Data Cleaning & Feature Engineering

1. **Data loading:** imported the CSV with pandas.
2. **Initial exploration:** `df.info()` for structure and `df.describe()` for summary statistics.
3. **Missing values:** imputed the 37 missing `Review Rating` values with the **median rating of each product category**.
4. **Column standardization:** renamed columns to `snake_case`.
5. **Feature engineering:**
   - `age_group`: customer ages binned into four quartile-based groups (`Young_Adult`, `Adult`, `Middle_aged`, `Cenior`).
   - `purchase_frequency_days`: purchase frequency text (e.g. Weekly, Quarterly) converted to a number of days.
6. **Consistency check:** `discount_applied` and `promo_code_used` matched on every row, so `promo_code_used` was dropped.
7. **Database integration:** loaded the cleaned DataFrame into a PostgreSQL table (`customer`) with SQLAlchemy and psycopg2.

## 🗄️ SQL: Business Questions

All queries run against the `customer` table in PostgreSQL.

| # | Business question | Result |
|---|---|---|
| 1 | Revenue by gender | Male $157,890 · Female $75,191 |
| 2 | Discount users who spent at or above the average purchase | 839 customers |
| 3 | Top 5 products by average review rating | Gloves, Sandals, Boots, Hat, Skirt |
| 4 | Average purchase: Standard vs Express shipping | $58.46 vs $60.48 |
| 5 | Subscribers vs non-subscribers (customers, average spend, revenue) | 1,053 vs 2,847 customers; $59.49 vs $59.87 average spend |
| 6 | Top 5 products by share of discounted purchases | Hat, Sneakers, Coat, Sweater, Pants |
| 7 | Customer segments (New / Returning / Loyal) | 83 / 701 / 3,116 |
| 8 | Top 3 most purchased products per category | Window-function ranking per category |
| 9 | Are repeat buyers (more than 5 previous purchases) likely to subscribe? | 958 subscribed vs 2,518 not |
| 10 | Revenue contribution by age group | Young_Adult $62,143 (highest) |

## 📈 Power BI Dashboard

A one-page dashboard connected to the cleaned `customer` table.

- **KPI cards:** Total Customers (3,900), Total Revenue ($233,081), Average Purchase Amount ($59.76), Average Review Rating (3.75)
- **Visuals:** subscription status split, revenue by gender, revenue by category, revenue by age group, top 10 products by revenue
- **Slicers:** subscription status, gender, category, shipping type, payment method, plus a reset button

## 🔍 Key Findings

- **Subscriptions don't lift spend.** Only 27% of customers subscribe, and their average spend ($59.49) is about the same as non-subscribers ($59.87). Non-subscribers generate roughly 73% of revenue.
- **The customer base is very loyal.** About 80% of customers are in the Loyal segment (more than 10 previous purchases) and only 2% are New.
- **Discounts are widely used.** About 43% of purchases carry a discount, and half of the discounted purchases came from customers who spent above average anyway.
- **Men drive two thirds of revenue** (67.7%), mainly because there are more male customers; average spend per purchase is similar for both genders.
- **Clothing leads.** Clothing brings in about 45% of revenue, followed by Accessories (32%), Footwear (15%) and Outerwear (8%).
- **Revenue is evenly spread across age groups** (24% to 27% each).

## 💡 Business Recommendations

1. Redesign the subscription program with benefits that change behavior (free or faster shipping, early access, members-only offers).
2. Protect the loyal base with a points or tier program, and invest in acquiring new customers.
3. Use discounts more selectively and A/B test reduced discounts on the most discount-dependent products.
4. Grow the female customer base through targeted marketing and assortment.
5. Feature the best-rated products and review the lowest-rated ones (Shirt, Jeans, Blouse).
6. Cross-sell Footwear and bundle Outerwear with seasonal campaigns.
7. Recalibrate customer segment thresholds (80% in one segment is not very informative) and collect purchase dates to enable time-based analysis.

## 🛠️ Tech Stack

- **Python:** pandas, SQLAlchemy, psycopg2, Jupyter Notebook
- **Database:** PostgreSQL (pgAdmin)
- **BI:** Power BI Desktop

## ▶️ How to Run

1. Clone the repository and install the dependencies:
   ```bash
   pip install pandas sqlalchemy psycopg2-binary jupyter
   ```
2. Create a PostgreSQL database named `customer_behavior`.
3. Open `Customer_Shopping_behavior.ipynb`, update the connection settings (use your own credentials, and avoid committing passwords to GitHub), and run all cells. This cleans the data and loads it into the `customer` table.
4. Run the queries in the `sql/` folder in pgAdmin or `psql`.
5. Open `Customer_Behavior.pbix` in Power BI Desktop and refresh the data source to point to your database.

## 👤 Author

**[Your Name]**: [LinkedIn](https://www.linkedin.com/) · [GitHub](https://github.com/)
