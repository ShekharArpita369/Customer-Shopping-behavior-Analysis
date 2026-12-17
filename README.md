# 🛍️ Customer Shopping Behavior Analysis

An end-to-end data analytics project that explores customer shopping behavior using **Python**, **PostgreSQL** and **Power BI**. The goal is to understand spending patterns, shopping preferences, subscription trends and purchasing behavior, and to turn them into data-driven business recommendations.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Dataset](#-dataset)
- [Tech Stack](#-tech-stack)
- [Project Workflow](#-project-workflow)
- [Exploratory Data Analysis (Python)](#-exploratory-data-analysis-python)
- [SQL Analysis (PostgreSQL)](#-sql-analysis-postgresql)
- [Power BI Dashboard](#-power-bi-dashboard)
- [Key Insights](#-key-insights)
- [Business Recommendations](#-business-recommendations)
- [Repository Structure](#-repository-structure)
- [How to Run](#-how-to-run)
- [Author](#-author)

---

## 📖 Project Overview

This project analyzes transactional data from **3,900 purchases** across multiple product categories. It identifies:

- How much different customer groups spend (gender, age group, subscription status)
- Which products are the most popular, best rated and most discount-dependent
- How shipping type and subscriptions relate to spending
- How customers split into New, Returning and Loyal segments

The findings are presented in an interactive Power BI dashboard and summarized as actionable business recommendations.

---

## 📂 Dataset

| Property | Value |
|---|---|
| Total records | 3,900 |
| Total features | 18 |
| Missing values | 37 in `Review Rating` |

**Key data categories**

- **Customer information:** Age, Gender, Location, Subscription Status
- **Purchase details:** Item Purchased, Category, Purchase Amount (USD), Season, Size, Color
- **Shopping behavior:** Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type, Payment Method

---

## 🧰 Tech Stack

| Tool | Purpose |
|---|---|
| **Python** (Pandas) | Data loading, cleaning, feature engineering |
| **PostgreSQL** | Business analysis using SQL |
| **Power BI** | Interactive dashboard and visualization |
| **Jupyter Notebook** | Exploratory analysis |

---

## 🔄 Project Workflow

```
Raw Data (CSV)  →  Python (Cleaning + EDA)  →  PostgreSQL (SQL Analysis)  →  Power BI (Dashboard)  →  Business Recommendations
```

---

## 🐍 Exploratory Data Analysis (Python)

The data was prepared and analyzed in Python to ensure quality and gain initial insights.

- **Data loading:** Imported the dataset using Pandas.
- **Initial exploration:** Checked structure with `df.info()` and distributions with `df.describe()`.
- **Missing data handling:** Imputed the missing `Review Rating` values using the **median rating of each product category**.
- **Column standardization:** Renamed columns to `snake_case` for readability.
- **Feature engineering:**
  - Created an `age_group` column by binning customer ages.
  - Created a `purchase_frequency_days` column from the purchase frequency data.
- **Data consistency check:** Found that `discount_applied` and `promo_code_used` were redundant, so `promo_code_used` was dropped.
- **Database integration:** Connected Python to PostgreSQL and loaded the cleaned DataFrame for SQL analysis.

---

## 🗄️ SQL Analysis (PostgreSQL)

Structured SQL queries were used to answer 10 business questions:

| # | Business Question | Result Highlight |
|---|---|---|
| 1 | **Revenue by gender** | Male: $157,890 · Female: $75,191 |
| 2 | **High-spending discount users** (used a discount but spent above average) | 839 customers |
| 3 | **Top 5 products by average rating** | Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80), Skirt (3.78) |
| 4 | **Shipping type comparison** (Standard vs Express) | Standard: $58.46 · Express: $60.48 avg. spend |
| 5 | **Subscribers vs non-subscribers** | 1,053 subscribers (avg. $59.49) vs 2,847 non-subscribers (avg. $59.87) |
| 6 | **Most discount-dependent products** | Hat (50.00%), Sneakers (49.66%), Coat (49.07%), Sweater (48.17%), Pants (47.37%) |
| 7 | **Customer segmentation** (New / Returning / Loyal) | Loyal: 3,116 · Returning: 701 · New: 83 |
| 8 | **Top 3 products per category** | e.g. Jewelry (Accessories), Blouse (Clothing), Sandals (Footwear), Jacket (Outerwear) |
| 9 | **Repeat buyers (>5 purchases) and subscriptions** | 958 subscribed vs 2,518 not subscribed |
| 10 | **Revenue by age group** | Young Adult: $62,143 · Middle-aged: $59,197 · Adult: $55,978 · Senior: $55,763 |

---

## 📊 Power BI Dashboard

An interactive **Customer Behavior Dashboard** was built to present the insights visually.

**KPIs**
- 👥 **3.9K** customers
- 💵 **$59.76** average purchase amount
- ⭐ **3.75** average review rating

**Visuals**
- % of customers by subscription status (27% subscribed, 73% not)
- Revenue and sales by category
- Revenue and sales by age group

**Filters:** Subscription Status, Gender, Category, Shipping Type

> 📸 The full dashboard is available in [`customer_behavior_dashboard.pbix`](customer_behavior_dashboard.pbix). Open it in Power BI Desktop.

---

## 💡 Key Insights

- **Male customers generate roughly twice the revenue of female customers** in this dataset.
- **Average spend is almost identical** for subscribers ($59.49) and non-subscribers ($59.87), so subscriptions do not currently drive higher spend per purchase.
- **Only 27% of customers are subscribed**, which leaves a large room for growth.
- **Most customers (3,116 of 3,900) fall into the Loyal segment**, while very few are new.
- **Express shipping users spend slightly more** than Standard shipping users.
- **Young Adults contribute the most revenue**, though the gap between age groups is small.
- **Several products depend heavily on discounts**, with about half of their purchases made with a discount.

---

## ✅ Business Recommendations

- **Boost subscriptions:** Promote exclusive benefits for subscribers.
- **Customer loyalty programs:** Reward repeat buyers to move them into the "Loyal" segment.
- **Review discount policy:** Balance sales boosts with margin control.
- **Product positioning:** Highlight top-rated and best-selling products in campaigns.
- **Targeted marketing:** Focus efforts on high-revenue age groups and express-shipping users.

---

## 📁 Repository Structure

```
Customer-Shopping-behavior-Analysis/
│
├── customer_shopping_behavior_dataset.csv     # Raw dataset (3,900 records)
├── customer_behavior_sql_queries.sql          # PostgreSQL business queries
├── customer_behavior_dashboard.pbix           # Power BI dashboard
├── Customer Shopping Behavior Analysis.pdf    # Full project report
├── Customer shopping behavior ppt.pptx        # Project presentation
├── Problem Statement.pdf                      # Project problem statement
└── README.md
```

---

## ▶️ How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/ShekharArpita369/Customer-Shopping-behavior-Analysis.git
   cd Customer-Shopping-behavior-Analysis
   ```

2. **Install the Python dependencies**
   ```bash
   pip install pandas numpy sqlalchemy psycopg2-binary jupyter
   ```

3. **Clean the data in Python:** load `customer_shopping_behavior_dataset.csv` with Pandas and apply the cleaning steps described above (median imputation for `Review Rating`, snake_case columns, `age_group`, `purchase_frequency_days`, drop `promo_code_used`). Then load the cleaned DataFrame into PostgreSQL using SQLAlchemy.
   Update the database connection details (username, password, host, database name) for your setup.

4. **Run the SQL queries:** execute `customer_behavior_sql_queries.sql` in PostgreSQL (pgAdmin or `psql`).

5. **Open the dashboard:** open `customer_behavior_dashboard.pbix` in **Power BI Desktop**.

---

## 👤 Author

**Arpita Shekhar**
- GitHub: [@ShekharArpita369](https://github.com/ShekharArpita369)
- LinkedIn: [Arpita Shekhar](https://www.linkedin.com/in/arpita-shekhar3/)

---
