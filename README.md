# 📊 Telecom Customer Churn Analysis

A 4-page interactive Power BI report analyzing customer churn rates, revenue lost to churn, customer profiles, key churn drivers, and high-value customer churn, along with recommended actions for high-value customer retention.

---

## 📁 The Dataset

* **Source:** Maven Analytics’ *Telecom Customer Churn* dataset.
* **Scope:** Churn data for a fictional telecommunications company that provides phone and internet services to **7,043 customers** in California, including details about customer demographics, location, services, and current status.
* **Structure:** The dataset consists of two tables—a fact table with customer data and a geographic dimension table.

---

## ❓ Business Questions

The analysis aims to answer the following questions:

1. How many customers joined the company during the last quarter?
2. What is the customer profile for a customer that churned, joined, and stayed? Are they different?
3. What seem to be the key drivers of customer churn?
4. Is the company losing high-value customers? If so, how can they retain them?

---

## 🗂️ Report Structure

### 1. Executive Overview

* **Purpose:** Answer how many customers joined/churned and frame the financial stakes.

![Executive Overview](page1.png)

### 2. Customer Profiles

* **Purpose:** Answer whether the three groups differ and highlight onboarding risks.

![Customer Profiles](page2.png)

### 3. Key Churn Drivers

* **Purpose:** Answer what is driving churn across both stated reasons and behavioral risk factors.

![Key Churn Drivers](page3.png)

### 4. High-Value Retention & Action List

* **Purpose:** Answer if the company is losing high-value customers and deliver an actionable win-back view.

![High-Value Retention & Action List](page4.png)

---

## 💡 Key Insights

* **New customer growth:** **454** new customers joined, all in the last quarter, representing **6.45%** of the total customer base.
* **Overall churn & revenue impact:** **26.54%** of all customers churned (**1,869**), resulting in **\$3.68M** in revenue loss—i.e., **17.24%** of total revenue.
* **Contract exposure:** Of all contract types, **Month-to-Month** contracts have the highest churn rate (**45.84%**), representing **\$2.49M** in revenue lost to churn.
* **Top churn category:** **Competitors** drive the largest revenue loss by churn category (**\$1.69M**), followed by **dissatisfaction** (**\$0.62M**).
* **Distinct customer profiles:** The three customer groups are meaningfully different across tenure, contract commitment, monthly spend, internet type, and demographics:
  * **Churned customers** are older, mostly unmarried with few dependents/referrals, paying the highest average monthly bill (**\$73.35**) on Month-to-Month contracts (**88.6%**) and Fiber Optic (**66.1%**).
  * **Stayed customers** are far more anchored—majority married (**56.1%**), averaging **41 months** tenure and **2.61** referrals, with **67.2%** locked into 1- or 2-year contracts.
  * **Joined customers** are younger, unmarried (**81.5%**), starting on lower-cost plans (**\$42.78/mo**), and heavily clustered on Month-to-Month (**89.9%**).
* **Drivers of churn:** **Competitors** and **service attitude** are the key stated churn drivers. Among internet subscribers, lack of add-on services (especially **Online Security** and **Premium Tech Support**) correlates with substantially higher churn rates.
* **High-value customer risk:** The company is losing high-value customers disproportionately. The high-value churn rate (**33.03%**) is well above the overall average rate, driving **61.55%** of revenue losses (**\$2.27M**). **78.5%** of high-value churn (**457 of 582**) is on Month-to-Month contracts, **94.7%** (**551**) uses Fiber Optic, and losses cluster heavily in **San Francisco (208)** and **San Diego (165)**.

---

## 🎯 Recommendations

### Overall

* Convert **Month-to-Month** contracts to annual plans.
* Audit **Offer E**.
* Investigate competitor-driven losses.

### High-Value Customers

* Prioritize **At-Risk High-Value** Month-to-Month Fiber Optic accounts—especially those missing **Online Security** or **Premium Tech Support**—with annual-plan + security bundle offers to lock in retention.
* Focus retention budget on the **San Francisco** and **San Diego** areas.

---

## 🛠️ Technical Execution

### 🧹 Data Cleaning and Preparation in Power Query

* Verified column headers and checked data types for all columns.
* Checked uniqueness of primary keys (`Customer ID`, `ZIP Code`).
* Normalized structural nulls & blanks:
  * Replaced empty strings/nulls in `Offer` with `"None"`.
  * Replaced nulls in `Churn Category` and `Churn Reason` with `"Not Applicable"`.
  * For internet add-ons (`Online Security`, `Premium Tech Support`, `Unlimited Data`, etc.) and `Multiple Lines`, replaced nulls with `"No"` (and `Internet Type` with `"No Internet"`), matching the dictionary's service definitions.
* Added helper columns & flags:
  * `Tenure Bucket` (`0-6 Months`, `7-12 Months`, `13-24 Months`, `25+ Months`) and `Age Group` (`18-29`, `30-44`, `45-59`, `60+`).
  * `Is Churned` (`1`/`0` from `Customer Status = "Churned"`).
  * `Has Negative Monthly Charge` flag for the **120 rows** where `Monthly Charge < 0` (min `-10.00`), allowing transparent filtering or auditing.
  * Added a helper sort-order column to fix chronological sorting for `Tenure Bucket`.

### 🧩 Data Modeling

* Connected the two tables with a **one-to-many** relationship in a star schema.
* Created a dedicated **Measures Table** to organize all DAX measures.

### 📐 DAX Measures

* **Page 1:** `Total Customers`, `Joined Customers`, `Churned Customers`, `Stayed Customers`, `Churn Rate %`, `Total Revenue`, `Revenue Lost to Churn`, `Revenue Lost Share %`, `Monthly Revenue`, `Monthly Revenue Lost`
* **Page 2:** `Average Age`, `Married %`, `Average Dependents`, `Average Referrals`, `Average Tenure`, `Average Monthly Charge`, `Month-to-Month Share %`, `Fiber Optic Share %`, `Bank Withdrawal Share %`, `Paperless Billing Share %`, `% of All Churn`
* **Page 3:** Service-based add-on churn measures filtered to active **Internet Service** subscribers to prevent non-internet accounts from distorting the `"No"` cohort.
* **Page 4:** `High-Value Monthly Charge`, `High-Value Cutoff (Monthly)`, `High-Value Customers`, `High-Value Churned`, `High-Value Churn Rate %`, `High-Value Revenue Lost`, `Monthly High-Churn Revenue Lost`, `% of All High-Value Churn`, `Recommended Action`

---

## 🤖 AI Disclosure

AI was used to brainstorm, build a `.json` theme file, and assist with some of the DAX measures. All DAX measures have been verified.
