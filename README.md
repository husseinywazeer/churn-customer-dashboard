# 📊 Telecom Customer Churn Analysis – Power BI

## 🧩 Overview
This project analyzes customer churn data from a telecom company to identify the key factors driving customer attrition and provide data-driven insights to improve retention strategies and reduce revenue loss.

The interactive **Power BI dashboard** visualizes customer behaviors, payment methods, contract types, and demographics to help management make informed strategic decisions.

---

## ⚙️ Tools & Technologies Used

| Tool / Technology | Purpose |
|--------------------|----------|
| **Power BI** | Data visualization and dashboard creation |
| **Power Query** | Data cleaning and transformation |
| **DAX (Data Analysis Expressions)** | Calculated KPIs and measures |
| **Excel / CSV Dataset** | Data source |
| **SQL (optional)** | For initial data exploration |
| **GitHub** | Project documentation and sharing |

---

## 🧹 Data Preparation
- Cleaned null and inconsistent values.
- Transformed categorical columns (`Churn`, `Contract`, `PaymentMethod`, etc.).
- Created **calculated measures**:
  - `Churn Rate = DIVIDE(COUNT(Churn="Yes"), COUNT(CustomerID))`
  - `Retention Rate = 1 - Churn Rate`
  - `Avg Revenue per User (ARPU)`
  - `Lost Revenue due to Churn`

---

## 📈 Key Metrics (KPIs)

| Metric | Value | Description |
|---------|--------|-------------|
| **Total Customers** | 7.03K | Total customer base |
| **Churned Customers** | 1.87K | Customers who left |
| **Churn Rate** | 26.58% | Percentage of churned customers |
| **Active Customers** | 5.16K | Retained customers |
| **Retention Rate** | 73.42% | Customer loyalty rate |
| **Total Revenue** | 16.06M | Total company revenue |
| **Lost Revenue** | 2.86M | Revenue lost due to churn |
| **Avg Revenue per User (ARPU)** | 2.28K | Average revenue per customer |

---

## 🔍 Insights & Analysis

### 1️⃣ By Payment Method
- **Electronic Check** users show the highest churn rate (**45%**).  
- **Credit Card** and **Bank Transfer** users have much lower churn (~15-16%).  
💡 *Insight:* Customers paying electronically are more likely to leave — review e-payment experience and satisfaction.

---

### 2️⃣ By Customer Value Segment
- **High Value customers:** 34.01% churn rate  
- **Medium Value:** 29.54%  
- **Low Value:** 11.63%  
💡 *Insight:* Losing high-value customers has a major financial impact — prioritize retention offers.

---

### 3️⃣ By Contract Type
- **Monthly contracts**: 42.71% churn rate  
- **Yearly/Biennial contracts**: Much lower churn (~11%)  
💡 *Insight:* Long-term contracts significantly reduce churn — consider incentivizing annual plans.

---

### 4️⃣ By Demographics
- **No Partner:** 32.98% churn  
- **No Dependents:** 31.28% churn  
💡 *Insight:* Customers with family commitments are more stable; tailor family-oriented offers.

---

### 5️⃣ By Senior Citizen
- **Senior customers**: 41.68% churn  
- **Non-senior customers**: 23.65% churn  
💡 *Insight:* Senior citizens need better support or targeted packages to reduce their churn risk.

---

## 💡 Business Recommendations
1. Offer **discounts and loyalty programs** for long-term contracts.  
2. Improve **electronic payment user experience**.  
3. Launch **exclusive retention campaigns** for high-value customers.  
4. Develop **senior-friendly plans** with better service or pricing.  
5. Build a **predictive churn model** using Python or Power BI ML.

---

## 🧠 Business Impact
- Improved customer retention and loyalty understanding.  
- Identified the most vulnerable customer segments.  
- Supported data-driven decision-making for telecom customer management.  
- Can be extended to include **AI-driven churn prediction**.

---

## 📁 Project Structure
<img width="1366" height="730" alt="image" src="https://github.com/user-attachments/assets/49919bab-7685-4c03-865d-edc9f6899505" />
<img width="1366" height="730" alt="image" src="https://github.com/user-attachments/assets/230be85d-812e-45e4-b2a7-beeecd41f080" />
<img width="1366" height="729" alt="image" src="https://github.com/user-attachments/assets/bb9628bd-670d-4b3c-973e-7a5316f76aa0" />




