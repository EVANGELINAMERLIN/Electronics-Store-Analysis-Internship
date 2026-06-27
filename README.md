Task Title  : Retail Store Sales & Customer Behavior Analysis
Task ID     : DA-INT-1
Your Name   : EVANGELINA MERLIN J
Domain      : Data Analytics

DESCRIPTION

This project analyzes Electronics Store sales data to identify revenue patterns,
customer behavior, and business opportunities using Exploratory Data Analysis,
Machine Learning, and Interactive Dashboards.

A realistic dataset of 1,250 transactions was created covering 6 product
categories across 10 major Indian cities for the full year 2024.


KEY STEPS PERFORMED

1. DATASET CREATION
   - Created realistic Electronics Store dataset with 1,280 records
   - 12 columns including Transaction_ID, Customer_ID, Product_Category,
     Product_Name, Quantity, Unit_Price, Total_Amount, Purchase_Date,
     Customer_City, Payment_Method, Customer_Age_Group, Is_Returned
   - Intentional messy data injected (nulls, duplicates, inconsistent formats)
     to simulate real-world data quality issues

2. DATA CLEANING (9 Steps)
   - Removed 30 duplicate rows (drop_duplicates)
   - Fixed 22 missing Customer_ID values (fillna CUST_UNKNOWN)
   - Recovered 40 missing Unit_Price values (Total_Amount / Quantity)
   - Standardized inconsistent Payment_Method formats (replace mapping)
   - Parsed Purchase_Date from string to datetime (pd.to_datetime)
   - Extracted Month, Month_Name, Quarter, Day_of_Week features
   - Validated and recalculated Total_Amount (Unit_Price x Quantity)
   - Standardized text columns (str.strip + str.title)
   - Added Customer_Segment (Gold / Silver / Bronze) based on spend

3. EXPLORATORY DATA ANALYSIS (EDA)
   - Monthly Sales Trend (seasonal patterns identified)
   - Top 10 Products by Revenue
   - Category Performance Analysis
   - Revenue by City (Geographic Analysis)
   - Payment Method Distribution
   - Customer Age Group Analysis
   - Peak Sales Days Analysis
   - Quarterly Performance
   - Customer Segment Analysis

4. FEATURE ENGINEERING
   - Month, Quarter, Day_of_Week extracted from Purchase_Date
   - Customer_Segment (Gold / Silver / Bronze) based on total spend
   - Price_Range buckets (Budget / Mid / Premium / High-End / Luxury)
   - Return_Rate per customer calculated
   - RFM Score (Recency, Frequency, Monetary) for each customer

5. DATA VISUALIZATION
   - 9 EDA charts (bar, pie, scatter, box, Q-Q plots)
   - Correlation Heatmap
   - Revenue Distribution Analysis
   - Price Elasticity Analysis
   - RFM Segment Distribution
   - Customer DNA Cards (Gold / Silver / Bronze)
   - KPI Monitoring Dashboard (12 KPI cards)
   - Sales Forecast Chart (actual vs predicted)

6. MACHINE LEARNING & STATISTICAL ANALYSIS
   - Correlation Analysis (Pearson correlation matrix)
   - One-Way ANOVA Test (category vs revenue significance)
   - Linear Regression for Sales Forecasting (Q1 2025 prediction)
   - RFM Customer Segmentation (Champions / Loyal / Potential / At Risk)
   - Price Elasticity Analysis (quantity vs price range)

7. CUSTOMER SEGMENTATION
   - Gold   : Total Spend >= Rs.2,00,000 (VIP customers)
   - Silver : Total Spend >= Rs.80,000  (Mid-tier customers)
   - Bronze : Total Spend <  Rs.80,000  (Entry-level customers)
   - RFM Segments: Champions, Loyal, Potential, At Risk, Lost

8. BUSINESS INSIGHTS & RECOMMENDATIONS
   - Best performing products identified
   - Underperforming categories analyzed
   - Seasonal trends documented
   - Geographic revenue opportunities mapped
   - Customer behavior patterns explained
   - 10 actionable business recommendations provided

BONUS FEATURES IMPLEMENTED

* AI-POWERED DASHBOARD (ai_dashboard.html)
  - Interactive dark-theme dashboard built with Plotly
  - 8 interactive charts with hover, zoom, filter features
  - 'Ask AI Insights' button with 11 topic buttons
  - Instant AI analysis for each chart topic
  - KPI cards at top showing key business metrics
  - Open in Chrome browser — no installation needed!

* CUSTOMER DNA CARDS (customer_dna_cards.png)
  - Visual profiling cards for Gold / Silver / Bronze segments
  - Shows avg spend, orders, return rate, favourite category
  - Personality description and marketing strategy per segment
  - Dark theme professional design

* SALES FORECASTING (forecast_chart.png + sales_forecast.csv)
  - Linear Regression model trained on 12 months of data
  - Predicted revenue for Jan, Feb, Mar 2025 (Q1 2025)
  - Forecast chart showing actual 2024 + predicted 2025
  - Business recommendations based on forecast trends

* KPI MONITORING DASHBOARD (kpi_dashboard.png)
  - 12 KPI cards in professional dark theme layout
  - Total Revenue, Orders, Avg Order Value, Customers
  - Return Rate, MoM Growth, Gold Revenue Share, Q4 Share
  - Top Category, Top City, Top Payment, Product Count
  - Monthly revenue trend chart at bottom

* RFM ANALYSIS (rfm_analysis.csv + stat5_rfm.png)
  - Recency, Frequency, Monetary scoring for all customers
  - Customer segments: Champions, Loyal, Potential, At Risk, Lost
  - Revenue and order count per RFM segment

* AUTO-GENERATED PDF REPORT (analytics_report.pdf)
  - 7-page professional report auto-generated using ReportLab
  - Cover page with executive KPI summary table
  - Dataset description and data cleaning documentation
  - 5 charts embedded in report
  - Key insights and business recommendations

* ADVANCED STATISTICAL ANALYSIS
  - Correlation Heatmap (Pearson matrix)
  - Revenue Distribution (Histogram + Boxplot + Q-Q Plot)
  - One-Way ANOVA Test (F-statistic and P-value)
  - Price Elasticity Analysis (price vs quantity relationship)

HOW TO RUN:

1. MAIN ANALYSIS NOTEBOOK:
   - Open Anaconda Navigator
   - Launch Jupyter Notebook
   - Open notebook.ipynb
   - Make sure cleaned_dataset.csv is in same folder
   - Click Kernel > Restart & Run All

2. AI DASHBOARD:
   - Find ai_dashboard.html in this folder
   - Right click -> Open with -> Google Chrome
   - View all 8 interactive charts
   - Click 'Ask AI Insights' button (bottom right corner)
   - Click any topic button for instant AI analysis

3. PDF REPORT:
   - Open analytics_report.pdf
   - Works with any PDF viewer (Adobe, Chrome, Edge)


SOURCE CODE:
  notebook.ipynb                 Complete Jupyter notebook with all code
                                 (Data generation, cleaning, EDA,
                                  ML models, forecasting, visualizations)

KEY RESULTS

  Total Revenue       : Rs.71.9M
  Total Orders        : 1,250
  Average Order Value : Rs.57,494
  Unique Customers    : 382
  Return Rate         : 8.3%
  Peak Month          : November (Diwali festive season)
  Top Product         : iPhone 15 Pro
  Top Category        : Smartphones (40%+ revenue share)
  Top City            : Mumbai
  Top Payment Method  : UPI (38%+ transactions)
  Q4 Revenue Share    : ~40% of annual revenue
  Gold Customer Share : High revenue despite small count

BUSINESS INSIGHTS SUMMARY

  1. Festive Season (Oct-Dec) drives 40% of annual revenue
  2. iPhone 15 Pro and MacBook Air M3 are top revenue products
  3. Smartphones + Laptops contribute 60%+ of total revenue
  4. Mumbai and Delhi are top revenue cities
  5. UPI dominates payments — India digital revolution
  6. Age 26-35 are the biggest spenders (young professionals)
  7. Weekends generate 30%+ more revenue than weekdays
  8. Gold customers are few but drive majority of revenue
  9. Accessories have high orders but low revenue per order
  10. Jaipur and Lucknow are untapped Tier-2 markets


TOP RECOMMENDATIONS

  1. Launch Diwali Mega Sale every October
  2. VIP Loyalty Program for Gold segment customers
  3. Bundle Accessories with Smartphones and Laptops
  4. Expand marketing to Tier-2 cities (Jaipur, Lucknow)
  5. Offer UPI cashback to reduce Cash on Delivery returns
  6. No-Cost EMI on premium products (iPhone, MacBook)
  7. Weekend flash sales every Saturday
  8. Student discounts for Age 18-25 segment
  9. January clearance sale to recover Q1 slowdown
  10. Monthly KPI review system for proactive management

