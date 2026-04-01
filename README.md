# Indian Digital Banking: Online Fraud Pattern Analysis

![Dashboard Overview](screenshots/1.png) 

## 📌 Project Overview
This Power BI dashboard analyzes online fraud patterns in Indian digital banking using a comprehensive dataset of ~1200 transactions. It provides actionable insights into fraud hotspots, temporal trends, demographics, and high-risk segments to help banks and cybersecurity teams prevent financial fraud.

## 🎯 Objectives
- Monitor key fraud metrics: total cases, amount lost, average loss, and YoY growth.
- Identify geographic fraud hotspots (states/cities).
- Analyze fraud trends over time (monthly, hourly) and by age group.
- Determine which card types and purchase categories are most targeted.
- Provide data-driven recommendations for fraud prevention.

## 📊 Dataset
- **Source:** [Comprehensive Indian Online Fraud Dataset](https://www.kaggle.com/datasets/kumarperiya/comprehensive-indian-online-fraud-dataset)
- **Rows:** ~1,200 transactions
- **Period:** September 2023 – April 2024
- **Key Columns:** `transaction_time`, `amount`, `is_fraudulent`, `card_type`, `location`, `age`, `purchase_category`

## 🛠️ Technologies Used
- **Power BI Desktop** – Data modeling, DAX calculations, and interactive visualizations
- **Power Query Editor** – Data cleaning and transformation (ETL)
- **DAX (Data Analysis Expressions)** – Custom measures and calculated columns
- **Custom Dark Theme** – #0A0A0A background, #00FF41 accent

## 📐 Data Model
- **Star Schema:** Fact table (`Indian Online Fraud`) + Date table (`Date_Table`)
- **Relationships:** Active relationship between `Transaction Date` (fact) and `Date` (date table)
- **Date Table:** Created using `CALENDAR` with columns for `Year`, `Month Year`, `MonthNo`

## 📈 Dashboard Pages

### 1. Overview
- KPI cards: Total Fraud Cases (1,133), Total Amount Lost (₹7.04M), Avg Loss (₹6.21K), YoY Growth (85.13%)
- Donut chart: Fraud vs. Non-Fraud split
- Slicers: Year, Card Type, Purchase Category

### 2. Geographic Hotspots
- Filled map of India: State-wise fraud loss
- Clustered bar chart: Top 10 cities by fraud loss
- Table: City-wise fraud cases and amount lost

### 3. Trends & Time Analysis
- Line chart: Monthly fraud cases & loss
- Column chart: Fraud by hour of day (peak 10 PM – 2 AM)
- Area chart: Loss by age group (26-35 most affected)

### 4. Insights & Recommendations
- Matrix: Fraud loss by card type (credit cards highest)
- Treemap: Purchase category by loss (electronics most targeted)
- KPI: Average loss trend over time
- Text box: Key insights and actionable recommendations

## 🚀 How to Use
1. **Clone the repository** or download the `.pbix` file.
2. Open the file with **Power BI Desktop** (latest version).
3. Ensure the dataset path is correct (or refresh data from the original CSV).
4. Explore the interactive dashboards using slicers and filters.

## 📸 Screenshots
- [Overview](screenshots/1.png)
- [Geographic Hotspots](screenshots/2.png)
- [Trends & Time Analysis](screenshots/3.png)
- [Insights & Recommendations](screenshots/4.png)

## 📝 Key Insights
- **85.13% YoY growth** in fraud cases (2023–2024).
- **Credit cards** account for the highest fraud losses.
- **Digital** category is the most targeted.
- Fraud peaks between **12 AM – 7 AM**.
- Age group **50+** loses the most money.
- Top fraud-prone cities: **Ahmedabad, Mumbai, Delhi**.

## 🔮 Future Scope
- Real-time fraud data integration
- Predictive ML models for fraud scoring
- Row-level security for role-based access
- Mobile-optimized dashboard
- Expanded dataset with merchant and device information

## 🙌 Acknowledgements
- Dataset: Kaggle – Comprehensive Indian Online Fraud Dataset
- Power BI Documentation & Community
- Microsoft Learn Platform for tutorials/practice

## 📄 License
This project is for educational purposes as part of the Microsoft Elevate AICTE Internship.

---

**Created by Kushal Soni**  
📧 ofc.kusharu@gmail.com  
🔗 [GitHub Profile](https://github.com/kushal-soni-cyber)  
📅 14 March 2026
