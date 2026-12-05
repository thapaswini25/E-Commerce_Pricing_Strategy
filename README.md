# E-Commerce_Pricing_Strategy
# E-commerce Pricing Strategy Analysis

## 📌 Project Overview

This project analyzes Amazon India product data to understand the relationship between discount strategies, customer demand and product ratings. The primary objective is to identify potentially inefficient discounts and recommend category-specific pricing strategies through data-driven insights.

## 🎯 Business Objectives

- Identify product categories offering the highest discounts.
- Analyze the relationship between discount percentages and customer demand.
- Determine suitable discount ranges for different product categories.
- Examine the relationship between discounts and customer ratings.
- Identify potentially over-discounted products.

## 📂 Dataset

**Source:** [Amazon Sales Dataset – Kaggle](https://www.kaggle.com/datasets/karkavelrajaj/amazon-sales-dataset)

- Approximately 1,465 original records
- 16 attributes
- Product categories, original prices, discounted prices, ratings and rating counts

**Note:** Rating count is used as a proxy for customer demand because actual sales quantities are unavailable.

## 🛠️ Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Google Colab
- Microsoft Power BI
- DAX

## 📊 Project Workflow

1. Data collection and inspection
2. Data cleaning and preprocessing
3. Missing value and duplicate handling
4. Feature engineering
5. Exploratory data analysis
6. Discount strategy analysis
7. Interactive Power BI dashboard development
8. Business recommendations

## 📈 Dashboard Features

- Average discount percentage
- Median selling price
- Average customer rating
- Total products
- Median customer demand
- Category-wise discount analysis
- Discount band vs demand analysis
- Discount percentage vs customer rating
- Over-discounted product identification
- Interactive category, price and discount filters

## 💡 Business Recommendations

- Review products offering deep discounts but receiving low customer engagement.
- Test category-specific discount ceilings.
- Investigate low-rated products before increasing promotional discounts.
- Validate pricing recommendations through controlled A/B testing.

## ⚠️ Limitations

Rating count does not represent actual units sold. The dataset does not include product costs, profit margins or historical sales information. Therefore, the analysis identifies associations rather than causal relationships or confirmed financial losses.

## 🏁 Conclusion

This project demonstrates how Python and Power BI can support e-commerce pricing decisions through data cleaning, exploratory analysis, interactive visualization and business-oriented recommendations.
