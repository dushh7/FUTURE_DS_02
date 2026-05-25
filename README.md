# FUTURE_DS_02  
# Customer Retention & Churn Analysis

## 📌 Project Overview

Customer retention is one of the most important factors for any subscription-based business. Acquiring new customers is expensive, and businesses often lose revenue when existing customers stop using their services. This project focuses on understanding customer churn behavior and identifying the key factors that influence customer retention.

In this project, I analyzed a telecom customer dataset to uncover patterns related to customer churn, contract types, internet services, tenure, and billing behavior. The objective was to generate actionable business insights that can help companies improve customer retention strategies and reduce customer loss.

This project was completed as part of the Future Interns Data Science & Analytics Internship – Task 2.

---

# 🎯 Objectives

The main goals of this project were:

- Analyze customer churn behavior
- Identify customer segments with higher churn rates
- Understand retention trends and customer lifetime patterns
- Build an interactive Power BI dashboard for business insights
- Generate practical recommendations to reduce customer churn

---

# 🛠️ Tools & Technologies Used

| Tool | Purpose |
|---|---|
| Python | Data cleaning and analysis |
| Pandas | Data manipulation |
| Matplotlib | Data visualization |
| Seaborn | Statistical charts |
| Power BI | Interactive dashboard creation |
| Jupyter Notebook | Analysis workflow |
| GitHub | Project hosting and documentation |

---

# 📂 Dataset Information

Dataset Used:

## Telco Customer Churn Dataset (Kaggle)

https://www.kaggle.com/datasets/blastchar/telco-customer-churn

The dataset contains customer-level information such as:

- Customer demographics
- Subscription details
- Contract type
- Monthly and total charges
- Internet services
- Customer tenure
- Churn status

---

# 📁 Project Structure

```text
FUTURE_DS_02
│
├── data
│   ├── WA_Fn-UseC_-Telco-Customer-Churn.csv
│   └── cleaned_churn_data.csv
│
├── images
│   ├── churn_distribution.png
│   ├── churn_by_contract.png
│   ├── churn_by_internetservice.png
│   ├── monthlycharges_vs_churn.png
│   ├── tenure_distribution.png
│   └── dashboard_preview.png
│
├── dashboard
│   └── churn_dashboard.pbix
│
├── notebooks
│   └── churn_analysis.ipynb
│
└── README.md
```

---

# 🧹 Data Cleaning Process

Before analysis, the dataset was cleaned and prepared using Python.

### Data preprocessing steps included:

- Handling missing values
- Converting data types
- Removing unnecessary spaces
- Converting categorical values
- Checking duplicate records
- Creating analysis-ready columns

This helped ensure accurate analysis and visualization.

---

# 📊 Exploratory Data Analysis (EDA)

Several visualizations were created to understand customer churn patterns and retention behavior.

## Key analyses performed:

### ✅ Customer Churn Distribution

Analyzed the proportion of customers who stayed versus customers who churned.

---

### ✅ Contract Type vs Churn

Compared churn rates across:

- Month-to-month contracts
- One-year contracts
- Two-year contracts

---

### ✅ Internet Service Analysis

Studied churn behavior among:

- DSL users
- Fiber optic users
- Customers without internet service

---

### ✅ Monthly Charges Analysis

Examined whether customers with higher monthly charges were more likely to churn.

---

### ✅ Customer Tenure Analysis

Analyzed customer lifetime duration and retention behavior.

---

# 📈 Power BI Dashboard

An interactive Power BI dashboard was created to present insights in a business-friendly format.

## Dashboard Features

- KPI cards
- Churn distribution visualization
- Contract-based churn analysis
- Internet service analysis
- Customer tenure trends
- Interactive slicers and filters

---

# 🔍 Key Insights

## 1️⃣ Month-to-Month Customers Churn the Most

Customers using month-to-month contracts showed significantly higher churn rates compared to long-term contract customers.

### Business Meaning

Customers without long-term commitment are more likely to leave the service.

---

## 2️⃣ Long-Term Contracts Improve Retention

Customers with one-year and two-year contracts demonstrated much better retention behavior.

### Business Meaning

Longer contracts increase customer loyalty and reduce churn risk.

---

## 3️⃣ Fiber Optic Customers Show Higher Churn

Fiber optic users displayed relatively higher churn compared to DSL customers.

### Business Meaning

There may be pricing, service quality, or customer expectation issues affecting these users.

---

## 4️⃣ High Monthly Charges Increase Churn Probability

Customers paying higher monthly charges were more likely to discontinue the service.

### Business Meaning

Pricing strategies and value perception strongly influence customer retention.

---

## 5️⃣ New Customers Are More Vulnerable to Churn

Customers with shorter tenure had a higher tendency to leave the platform.

### Business Meaning

The early customer experience is critical for long-term retention.

---

# 💡 Business Recommendations

Based on the analysis, the following recommendations can help reduce customer churn:

### ✅ Encourage Long-Term Contracts

Offer discounts and incentives for annual or multi-year subscriptions.

---

### ✅ Improve Early Customer Experience

Focus on onboarding and engagement during the first few months.

---

### ✅ Review Pricing Strategies

Evaluate whether high monthly charges are impacting customer satisfaction.

---

### ✅ Improve Fiber Optic Customer Experience

Investigate service quality and support issues affecting fiber users.

---

### ✅ Build Customer Loyalty Programs

Introduce rewards and retention campaigns for long-term customers.

---

# 📸 Dashboard Preview

(Add your dashboard screenshot here)

```markdown
![Dashboard Preview](images/dashboard_preview.png)
```

---

# 🚀 Future Improvements

Future enhancements for this project may include:

- Machine learning churn prediction
- Advanced cohort analysis
- Customer segmentation models
- Automated reporting dashboards
- Retention forecasting

---

# 📚 Skills Gained

Through this project, I improved my skills in:

- Data cleaning
- Exploratory Data Analysis
- Business analytics
- Customer retention analysis
- Dashboard creation
- Data storytelling
- Power BI visualization
- Insight generation

---

# 📌 Internship Requirement Reference

This project follows the official guidelines provided by Future Interns for Task 2 – Customer Retention & Churn Analysis.

The internship also recommends maintaining a public GitHub repository using the naming format:

```text
FUTURE_DS_02
```

---

# 🔗 Connect With Future Interns

https://www.linkedin.com/company/future-interns/

---

# 🙌 Conclusion

This project provided valuable hands-on experience in customer retention analytics and business-focused data analysis. Instead of simply creating charts, the focus was placed on understanding customer behavior and generating meaningful insights that can support real business decisions.

Working on this project helped strengthen both technical and analytical skills while also improving dashboard development and storytelling abilities. It was a great opportunity to approach data analysis from a real-world business perspective and understand how analytics can directly impact customer retention and revenue growth.