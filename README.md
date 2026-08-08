# Churned_Customers_Analysis

# Customer Churn Analysis 📊

## 📌 Project Overview

Customer churn is one of the most important problems for subscription-based businesses. Losing customers directly affects revenue, while understanding *why* customers leave can help a company improve retention.

In this project, I performed an **Exploratory Data Analysis (EDA)** of a customer churn dataset using Python. The goal was to clean the data, understand customer characteristics, visualize churn patterns, and identify factors that appear to be associated with customer churn.

> **Note:** This project focuses on exploratory analysis and does not build a machine-learning model to predict churn.

---

## 🎯 Objectives

- Understand the structure and quality of the dataset
- Clean and prepare the data for analysis
- Analyze the overall customer churn rate
- Compare churn across customer demographics
- Investigate the relationship between churn and customer tenure
- Analyze churn across contract and payment methods
- Explore how subscribed services relate to churn
- Extract actionable business insights from the analysis

---

## 🛠️ Technologies & Libraries

- **Python**
- **Pandas** – data cleaning and manipulation
- **NumPy** – numerical operations
- **Matplotlib** – data visualization
- **Seaborn** – statistical visualization
- **Jupyter Notebook** – analysis environment

---

## 📂 Dataset

The dataset contains **7,043 customers and 21 columns**.

Some of the important features include:

| Feature | Description |
|---|---|
| `customerID` | Unique customer identifier |
| `gender` | Customer gender |
| `SeniorCitizen` | Whether the customer is a senior citizen |
| `Partner` | Whether the customer has a partner |
| `Dependents` | Whether the customer has dependents |
| `tenure` | Number of months the customer has stayed |
| `InternetService` | Type of internet service |
| `OnlineSecurity` | Online security subscription |
| `TechSupport` | Technical support subscription |
| `Contract` | Contract type |
| `PaymentMethod` | Customer payment method |
| `MonthlyCharges` | Monthly amount charged |
| `TotalCharges` | Total amount charged |
| `Churn` | Whether the customer left the service |

---

## 🧹 Data Cleaning & Preparation

The following preprocessing steps were performed:

1. Loaded the dataset using Pandas.
2. Inspected the dataset using `df.info()`.
3. Checked for missing values using `df.isnull().sum()`.
4. Checked for duplicate records.
5. Checked for duplicate customer IDs.
6. Converted `TotalCharges` from string to numeric.
7. Replaced blank `TotalCharges` values with `0` for customers with zero tenure and no recorded charges.
8. Converted the `SeniorCitizen` values from `0/1` into more readable `no/yes` categories.

This step was important because visualization and statistical analysis become much more reliable after the data types and missing values are handled properly.

---

# 📊 Exploratory Data Analysis

## 1. Overall Churn

The analysis shows that:

- **26.54% of customers have churned**
- **73.46% of customers have remained**

This means roughly **1 in every 4 customers** has left the service.

### Business Insight

A churn rate above 25% represents a significant retention problem. Reducing churn even by a few percentage points could potentially have a meaningful impact on customer lifetime value and revenue.

---

## 2. Churn by Gender

The analysis does not show a major difference in churn based on gender.

### Insight

Gender does not appear to be a strong standalone indicator of churn in this dataset. Therefore, customer-retention strategies should not rely heavily on gender segmentation.

---

## 3. Churn by Senior Citizen Status

Senior citizens show a noticeably higher churn proportion than non-senior customers.

From the analyzed data:

- Senior citizens: approximately **42% churn**
- Non-senior customers: approximately **24% churn**

### Insight

Senior customers may require more targeted onboarding, support, and retention strategies.

However, senior-citizen status alone does not explain *why* they churn. Other factors such as contract type, tenure, pricing, and services should be considered together.

---

## 4. Churn vs Tenure

The tenure distribution reveals a strong pattern:

- Customers with **very short tenure** are much more likely to churn.
- Churn is particularly concentrated among customers in the early stages of their relationship with the company.
- Customers with longer tenure are generally more likely to remain.

### Business Insight

The first few months appear to be a critical retention period.

Possible business actions include:

- Better onboarding for new customers
- Early customer satisfaction checks
- First-month and first-three-month retention campaigns
- Faster technical support for new customers
- Incentives encouraging customers to continue beyond the initial period

This suggests that improving the early customer experience could be more valuable than treating all customers equally.

---

## 5. Churn by Contract Type

Contract type shows one of the clearest relationships with churn.

Customers on **month-to-month contracts** are substantially more likely to churn than customers on longer-term contracts.

Longer contracts, particularly one-year and two-year contracts, show much lower churn levels.

### Business Insight

Customers without a long-term commitment have a much lower switching barrier.

Possible strategies:

- Offer discounts for annual contracts
- Provide benefits for upgrading from month-to-month plans
- Introduce loyalty rewards
- Identify high-risk month-to-month customers and target them with retention offers

> **Important:** The analysis shows an association between contract type and churn. It does not prove that changing a customer's contract will automatically prevent churn.

---

## 6. Churn by Payment Method

Payment method shows another strong pattern.

Customers using **Electronic Check** have a much higher churn proportion than customers using other payment methods.

Approximate churn rates from the analysis:

| Payment Method | Approx. Churn Rate |
|---|---:|
| Electronic Check | 45.3% |
| Mailed Check | 19.1% |
| Bank Transfer (Automatic) | 16.7% |
| Credit Card (Automatic) | 15.2% |

### Business Insight

Electronic-check customers are a high-risk segment.

The company could investigate:

- Whether electronic-check customers experience payment friction
- Whether failed or delayed payments contribute to churn
- Whether customers can be encouraged to use automatic payment methods
- Whether incentives can be offered for switching payment methods

This is a useful area for further business investigation because payment method may be connected to other customer characteristics as well.

---

## 7. Churn and Additional Services

The project also explored services such as:

- Phone Service
- Multiple Lines
- Internet Service
- Online Security
- Online Backup
- Device Protection
- Tech Support
- Streaming TV
- Streaming Movies

The analysis suggests that customers with additional support/security-related services can show different churn patterns compared with customers who do not use those services.

### Business Insight

Additional services may play a role in customer retention, but the relationship should be analyzed carefully.

For example, customers without technical support may churn more frequently, but this does **not necessarily mean** that adding technical support alone will prevent churn. Customer type, contract, tenure, and internet service may also influence the result.

---

# 🔍 Key Findings

| Factor | Finding | Business Importance |
|---|---|---|
| Overall churn | **26.54%** of customers churned | High |
| Tenure | Newer customers churn more frequently | Very High |
| Contract | Month-to-month customers have much higher churn | Very High |
| Payment method | Electronic Check has the highest churn rate | High |
| Senior Citizen | Higher churn proportion than non-seniors | Medium-High |
| Gender | No major difference observed | Low |

---

# 💡 Overall Conclusion

The analysis indicates that **customer churn is strongly associated with customer tenure, contract type, and payment method**.

The most important pattern is that customers who are relatively new and customers on **month-to-month contracts** are significantly more likely to leave. **Electronic Check** users also form a high-risk group, while **senior citizens** show a higher churn proportion than non-senior customers.

Based on these findings, a business could prioritize:

1. **Improving the onboarding experience for new customers**
2. **Converting high-risk month-to-month customers to longer-term contracts**
3. **Investigating why Electronic Check users churn at a higher rate**
4. **Providing targeted retention programs for senior customers**
5. **Using customer tenure and service usage to identify high-risk customers early**

The main lesson from the analysis is that **customer retention should be proactive rather than reactive**. Instead of waiting until a customer leaves, businesses can identify high-risk segments early and take action.

---

## 📈 Visualizations Created

The project includes visualizations for:

- Overall customer churn
- Churn percentage
- Churn by gender
- Churn by senior citizen status
- Churn distribution by tenure
- Churn by contract type
- Churn across customer services
- Churn by payment method

These visualizations make it easier to identify patterns that may not be obvious from raw data alone.

---

## 📁 Project Structure

```text
Customer-Churn-Analysis/
│
├── Customer_Churn_Analysis.ipynb
├── Customer Churn.csv
└── README.md
