# Blinkit-Sales-Dashboard (Power BI)

## 📌 Project Overview
This project analyzes sales, customer ratings, and outlet performance for **Blinkit** , India's last-minute delivery app. Built in **Microsoft Power BI**, this interactive dashboard provides actionable insights into product demand, outlet efficiency, and revenue drivers to support data-driven inventory and expansion decisions.

## 🎯 Business Objectives
* **Track Core KPIs:** Monitor Total Sales, Average Sales per transaction, Number of Items sold, and Average Customer Rating.
* **Analyze Outlet Performance:** Compare revenue and item distribution across different outlet sizes (Small, Medium, High), location tiers (Tier 1, Tier 2, Tier 3), and establishment years.
* **Identify Product Trends:** Evaluate sales performance by product categories (Item Types) and nutritional attributes (Fat Content).

![Dashboard Screenshot](Images/Final_Dashboard.png )

## 🛠️ Tools & Data Preparation
* **Business Intelligence Tool:** Microsoft Power BI Desktop
* **Data Cleaning & ETL (Power Query):**
  * Standardized inconsistent labels in the `Item Fat Content` column (e.g., merging *LF* and *low fat* into **Low Fat**, and *reg* into **Regular**).
  * Handled missing values and ensured accurate data types for numerical and categorical fields.
* **Data Modeling & DAX:** Built custom DAX measures for dynamic KPI cards (`Total Sales`, `Average Sales`, `No. of Items`, `Average Rating`) and interactive cross-filtering.
* **Dataset:** Blinkit Grocery Dataset (8,500+ rows covering product attributes, outlet details, and sales metrics).

## 📊 Dashboard Visuals & KPIs
* **KPI Cards:** Real-time summary of Total Sales, Average Sales, Total Items Sold, and Average Customer Rating.
* **Donut & Pie Charts:** Sales breakdown by **Fat Content** and **Outlet Size**.
* **Bar & Column Charts:** Revenue comparison across **Item Types** and **Outlet Location Tiers**.
* **Line / Area Chart:** Sales growth trend across **Outlet Establishment Years**.
* **Matrix Table:** Granular view comparing Outlet Types across Total Sales, Number of Items, Average Sales, Average Rating, and Item Visibility.

## Contributing

Contributions are welcome! If you have any suggestions for improving the analysis or adding new features, feel free to fork this repository, make your changes, and submit a pull request.

## Feedback 

If you have any feedback, questions, or concerns, please feel free to open an issue in this repository or contact ME at bhartisonawane30@gmail.com.

Thank you for using Blinkit Sales Analysis -Power BI! Enjoy analyzing your sales data and discovering insights to improve your business.