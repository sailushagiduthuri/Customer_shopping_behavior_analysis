# Customer Shopping Behavior Analysis

An end-to-end analysis of 3,900 purchases using **Python**, **PostgreSQL** and **Power BI**, to understand spending patterns, customer segments, product preferences and subscription behavior.

## Dataset
- 3,900 rows and 18 columns
- **Customer:** age, gender, location, subscription status
- **Purchase:** item, category, amount, season, size, color
- **Behavior:** discounts, promo codes, previous purchases, purchase frequency, review rating, shipping type
- 37 missing values in the review rating column

## Workflow
### 1. Data preparation (Python)
- Loaded and explored the data with pandas
- Filled missing review ratings with the median of each product category
- Renamed columns to snake case
- Created `age_group` and `purchase_frequency_days`
- Dropped `promo_code_used`, which duplicated `discount_applied`
- Loaded the cleaned data into PostgreSQL

### 2. Business analysis (SQL)
1. Revenue by gender
2. Discount users who spent above the average
3. Top 5 products by rating
4. Standard vs Express shipping
5. Subscribers vs non-subscribers
6. Most discount-dependent products
7. Customer segmentation (New, Returning, Loyal)
8. Top 3 products per category
9. Repeat buyers and subscriptions
10. Revenue by age group

### 3. Dashboard (Power BI)
An interactive dashboard with filters for subscription status, gender, category and shipping type.

## Key Findings
| Area | Result |
|---|---|
| Revenue by gender | Male $157,890, Female $75,191 |
| Top age group by revenue | Young Adult ($62,143) |
| Average purchase, subscribers vs non-subscribers | $59.49 vs $59.87 |
| Average purchase, Express vs Standard | $60.48 vs $58.46 |
| Customer segments | 3,116 Loyal, 701 Returning, 83 New |
| Highest rated product | Gloves (3.86) |
| Highest discount rate | Hat (50%) |

## Recommendations
- Promote exclusive benefits to boost subscriptions
- Reward repeat buyers to move them into the Loyal segment
- Review the discount policy to balance sales and margin
- Highlight top-rated and best-selling products in campaigns
- Target high-revenue age groups and express-shipping users

## How to Run
1. Install the libraries: `pip install pandas sqlalchemy psycopg2-binary jupyter`
2. Place `customer_shopping_behavior.csv` in the same folder as the notebook
3. Create a PostgreSQL database named `customer_behavior`
4. Open `Customer_Shopping_Behavior_Analysis.ipynb`, run the cells up to the PostgreSQL load, and enter your database password when asked
