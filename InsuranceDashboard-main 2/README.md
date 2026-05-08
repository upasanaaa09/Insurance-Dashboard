# 📊 Insurance Analytics Dashboard – Power BI

## 📌 Project Overview
This project is an **Insurance Analytics Dashboard** built in **Power BI** for **Prism Insurance Pvt. Ltd.**.  
It provides insights into **policies, claims, and customer feedback** to help management make data-driven decisions.  

The dashboard enables stakeholders to:
- Monitor **active vs inactive policies**
- Track **claim status (Settled, Pending, Rejected)**
- Analyze **premium revenue by policy type**
- Study **claim amount by customer age group**
- Understand **customer feedback sentiment**

---

## 🛠️ Tech Stack
- **Power BI Desktop**
- **Power Query** (ETL & Data Cleaning)
- **DAX (Data Analysis Expressions)**
- **Excel/CSV Data Sources**


---

## 📂 Data Model
- **Fact Table:** Policies & Claims  
- **Dimension Tables:** Customers, Policy Type, Dates  

This **star schema** improves query performance and makes reporting more efficient.  

---

## 📑 Dashboard Pages

### 🔹 1. Insurance Overview
- **KPIs:**  
  - Total Premium Amount → `5.97M`  
  - Total Coverage Amount → `600.33M`  
  - Total Claim Amount → `16.90M`  

- **Visuals:**  
  - Premium by Policy Type (Travel highest at `2.5M`)  
  - Active vs Inactive Policies (58% Active, 42% Inactive)  
  - Claims by Status → Rejected (4.4K) > Settled (3.4K) > Pending (2.3K)  
  - Claim Amount by Age Group → Adults highest (8.8M)  
  - Gender Distribution → 50% Male, 50% Female  

---

### 🔹 2. Customer Feedback
- **Word Cloud:** Extracted from customer comments  
- **Sentiment Analysis:**  
  - Excellent → 54 customers  
  - Needs Improvement → 39 customers  
  - Good → 4 customers  
- **Feedback Table:** Displays sentiment score + comments  

---

## 📊 Key Insights
- **Travel Insurance** generates the maximum revenue.  
- **Adults** file the highest claim amounts.  
- **42% of policies are inactive** → renewal challenges.  
- **Rejected claims** are higher than settled claims.  
- Customer sentiment is **mostly positive**, but some service issues exist.  

---

## ⚡ Challenges & Solutions
- **Data Cleaning:** Fixed nulls & inconsistent date formats using Power Query.  
- **Performance Issues:** Improved with star schema & summary tables.  
- **Policy Status Logic:** Created custom DAX to classify Active vs Inactive.  
- **Sentiment Analysis:** Categorized feedback using sentiment scores.  

---

## 🚀 Impact
- Automated reporting → reduced manual Excel work.  
- Improved decision-making with real-time dashboards.  
- Helped management **identify revenue trends, customer satisfaction levels, and claim bottlenecks**.  

---

## 📷 Screenshots
### Insurance Overview
![Insurance Overview](./screenshots/1.png)

### Customer Feedback
![Customer Feedback](./screenshots/2.png)


