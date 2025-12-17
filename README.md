# 📦 Blinkit Operational Performance & Delivery Analysis

## 📌 Project Overview
This project analyzes the **operational and delivery performance** of a quick-commerce platform using **Power BI**.  
The goal is to understand **revenue trends**, **order behavior**, and **delivery efficiency**, with a particular focus on identifying the root causes behind **low on-time delivery performance**.

The project follows a **business-first analytics approach**, moving from high-level KPIs to detailed operational drill-downs.

---

## 🎯 Business Questions
- How is revenue evolving over time?
- Are order volumes and average order value stable?
- Why is the **On-Time Delivery rate relatively low (~69%)**?
- Are delivery delays driven by distance, partners, or operational constraints?

---

## 🧠 Key Insights
- Revenue shows a **gradual downward trend**, despite relatively stable order volumes.
- Average Order Value (AOV) remains **consistent**, indicating pricing stability.
- On-time delivery performance (~69%) highlights **operational inefficiencies** rather than demand-related issues.
- Delivery distance does **not significantly impact** delivery performance.
- Delays are primarily **traffic-related**, with limited diagnostic detail available.
- Most delays are **moderate**, suggesting systemic process issues rather than extreme failures.

---

## 📊 Dashboard Structure

### 1️⃣ Executive Overview
- Total Revenue
- Total Orders
- Average Order Value (AOV)
- On-Time Delivery %
- Revenue Trend & Month-over-Month Growth (MoM)
- Business-oriented insight summary

### 2️⃣ Delivery Performance Analysis
- Delivery outcomes distribution (On-Time vs Delayed)
- Delay reasons analysis
- Operational drill-down to identify root causes
- Supporting insights and conclusions

### 3️⃣ Limitations & Next Steps
- Clear acknowledgment of dataset limitations
- Actionable recommendations for further analysis and process improvement

---

## 🏗️ Data Modeling
- **Star schema** design
- Fact tables:
  - Orders
  - Order Items
  - Delivery Performance
- Dimension tables:
  - Date
  - Customers
  - Products
- Clean relationships and proper granularity handling
- Incomplete months excluded to avoid misleading trends

---

## 🧮 Key Metrics & DAX Concepts
- Total Revenue
- Total Orders
- Average Order Value (AOV)
- On-Time Delivery %
- Month-over-Month Growth (MoM)
- Time intelligence using a dedicated Date dimension
- Business-safe handling of partial periods

---

## 🛠️ Tools & Technologies
- **Power BI**
- **DAX**
- **SQL**
- **Data Modeling**
- **Data Cleaning & Transformation**
- **Business Analytics & Storytelling**

---

## ⚠️ Limitations
- Delivery partner data is not aggregated at partner level.
- Delay reasons contain NULL values, limiting detailed root-cause analysis.
- Dataset represents historical data and may not capture seasonal effects or real-time traffic conditions.

---

## 🚀 Next Steps
- Improve delay reason logging and categorization.
- Analyze delivery performance by time of day and weekday.
- Correlate delivery delays with customer satisfaction and retention metrics.
- Extend analysis with real-time or enriched operational data.

---

## 🔗 Portfolio & Links
- **Power BI Portfolio:**  
  https://bogdancenusa19.github.io/PowerBI-Portfolio/index.html
- **GitHub Profile:**  
  https://github.com/bogdancenusa19

---

## 👤 Author
**Bogdan Cenusa**  
Data Analyst / BI & Automation-Oriented Professional
