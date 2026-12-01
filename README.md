# Customer Shopping Behaviour Analysis

A data analytics project exploring customer purchasing patterns, spending behaviour, discounts, product categories, and customer demographics.

## Project at a glance

The goal is to turn retail transaction data into useful business insights that can support decisions around customer behaviour, product categories, promotions, and purchasing trends.

## Repository contents

| File | Description |
|---|---|
| [customer_shopping_behavior.csv](./customer_shopping_behavior.csv) | Dataset used for the analysis |
| [Customer_beheviour.pbix](./Customer_beheviour.pbix) | Power BI report/dashboard |
| [LICENSE](./LICENSE) | Repository license |

## Dataset

The dataset contains customer and purchase attributes, including:

- Customer ID, age, and gender
- Item purchased, category, size, colour, and season
- Purchase amount, location, and review rating
- Subscription status and previous purchases
- Shipping type, discount, promo code, and payment method
- Frequency of purchases

## Analytics workflow

The documented project workflow is:

1. Load and inspect the raw customer shopping dataset.
2. Clean data and prepare fields for analysis.
3. Perform exploratory data analysis (EDA).
4. Explore customer, product, purchase, and promotion patterns.
5. Use SQL/PostgreSQL for analytical questions.
6. Present findings in an interactive Power BI dashboard.

```text
Customer Dataset
      |
      v
Data Understanding & Cleaning
      |
      v
Exploratory Data Analysis
      |
      v
SQL Analysis
      |
      v
Power BI Dashboard
      |
      v
Business Insights
```

## Tools and technologies

- **Python:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn, Power BI
- **Database:** SQL, PostgreSQL
- **Environment:** Jupyter Notebook
- **Version control:** Git and GitHub

## Dashboard

Open the [Power BI dashboard file](./Customer_beheviour.pbix) in Power BI Desktop.

## Notes

The repository currently contains the CSV dataset and Power BI file. The Python notebook and SQL query files described in the workflow are not currently included; add those source files to make the analysis fully reproducible.

## Future improvements

- Add the Python EDA notebook and SQL scripts.
- Document key findings with charts and quantified insights.
- Add dashboard screenshots for a quick preview.
- Include environment/dependency instructions for reproducibility.

---

Built as a practical data analytics project.
