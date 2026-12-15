# 🏦 Bank Customer Analytical Dashboard | Microsoft Excel

![Excel](https://img.shields.io/badge/Microsoft%20Excel-Data%20Analysis-green?logo=microsoftexcel)
![Status](https://img.shields.io/badge/Project-Completed-success)
![Industry](https://img.shields.io/badge/Industry-Banking-blue)
![Focus](https://img.shields.io/badge/Focus-Business%20Intelligence-orange)

##  Project Overview

This project focuses on transforming raw banking data into meaningful business insights through data cleaning, consolidation, analysis, and interactive dashboard development using Microsoft Excel.

The **Bank Customer Analytical Dashboard** provides management with a consolidated view of customer demographics, transaction behaviour, loan distribution, account preferences, and banking channel usage.

The project demonstrates how raw, fragmented banking data can be transformed into structured information that supports business intelligence and data-driven decision-making.

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Business Problem](#-business-problem)
3. [Project Objectives](#-project-objectives)
4. [Dataset Description](#-dataset-description)
5. [Tools and Technologies](#-tools-and-technologies)
6. [Data Cleaning and Preparation](#-data-cleaning-and-preparation)
7. [Data Analysis and Modelling](#-data-analysis-and-modelling)
8. [Dashboard Overview](#-dashboard-overview)
9. [Key Performance Indicators](#-key-performance-indicators)
10. [Key Business Insights](#-key-business-insights)
11. [Business Recommendations](#-business-recommendations)
12. [Project Limitations](#-project-limitations)
13. [Conclusion](#-conclusion)

---

##  Business Problem

The bank's customer, account, loan, and transaction information was distributed across five separate datasets.

The raw datasets contained:
- Missing values and incomplete records.
- Duplicate entries.
- Unnecessary blank rows and columns.
- Inconsistent data structures.
- No consolidated customer-level reporting.
- Limited visibility into transaction behaviour and loan exposure.

These challenges made it difficult for management to monitor customer activities, understand product preferences, and identify areas requiring strategic attention.

**Solution:** I developed an interactive Excel dashboard that consolidates the datasets, analyses customer and transaction patterns, and translates the findings into actionable business recommendations.

---

##  Project Objectives

- Clean and standardise raw banking datasets.
- Consolidate customer, account, loan, and transaction records.
- Develop an analysis-ready master dataset.
- Identify customer demographics and transaction patterns.
- Analyse loan distribution across gender and geographical locations.
- Evaluate account types and transaction channels.
- Build an interactive executive dashboard.
- Provide actionable recommendations to support management decisions.

---

## 📂 Dataset Description

The project uses five interconnected datasets:

| Dataset | Description |
|---|---|
| Customer | Customer demographics and personal information |
| Accounts | Account types and opening balances |
| Loan | Customer loan records and loan amounts |
| Transaction | Transaction dates, types, and transaction mediums |
| Transaction Time | Transaction time-related information |

### Dataset Statistics

| Metric | Value |
|---|---:|
| Total Customers | 2,941 |
| Total Transactions | 3,001 |
| Loan Records | Approximately 300 |
| Account Records | Approximately 3,000 |
| Transaction Period | January 2021 – May 2022 |
| Customer Age Range | 17–88 |
| Occupations | 199 distinct occupations |

---

##  Tools and Technologies

| Category | Tools / Techniques |
|---|---|
| Spreadsheet Application | Microsoft Excel |
| Data Cleaning | Removing duplicates, handling missing values, standardisation |
| Data Consolidation | VLOOKUP, XLOOKUP |
| Error Handling | IFERROR, IFNA |
| Conditional Logic | IF, AND |
| Data Modelling | Structured Excel Tables |
| Data Analysis | PivotTables |
| Data Visualisation | Column, Doughnut and Pie Charts |
| Dashboard Interactivity | Slicers |
| Reporting | KPI Cards and Business Insights |

---

##  Data Cleaning and Preparation

The following activities were performed:

1. Inspected all five datasets to understand their structure and relationships.
2. Removed unnecessary blank rows and empty columns.
3. Identified and removed duplicate records.
4. Standardised text fields and data formats.
5. Converted data ranges into structured Excel Tables.
6. Handled missing values using `IFERROR` and `IFNA`.
7. Used customer IDs and account numbers to connect related records.
8. Consolidated the information into a master dataset named `All Customer Detail`.

### Data Consolidation

The master dataset combines:

- Account Type
- Opening Balance
- Loan Amount
- Transaction Date
- Transaction Type
- Transaction Medium

---

##  Data Analysis and Modelling

I developed 11 PivotTables to investigate different aspects of the bank's operations.

The analysis focused on:

- Customer distribution by gender.
- Transaction types and frequencies.
- Transaction medium and channel preferences.
- Loan distribution by gender.
- Loan exposure across geographical locations.
- Customer account preferences.
- Banking product distribution.

### Calculated Fields

Two additional fields were created:

**1. Balance**

```excel
=Bank Deposit-Saving Accounts
```

**2. Reward**

A rule-based reward calculation was implemented. Customers with Current accounts and balances above ₦500,000 qualify for a 2% reward on their balance.

```excel
=IF(AND([@[Account Type]]="Current",[@Balance]>500000),[@Balance]*2%,0)
```

---

##  Dashboard Overview

The interactive dashboard provides a visual summary of the bank's customer and operational performance.

### Dashboard Features

- Executive KPI cards.
- Customer demographic analysis.
- Transaction behaviour analysis.
- Transaction channel distribution.
- Loan distribution by gender.
- Geographical loan exposure.
- Account type distribution.
- Interactive filtering capabilities.

### Dashboard Interactivity

Three slicers were integrated:

| Slicer | Function |
|---|---|
| Sex | Filters customer information by gender |
| Transaction Type | Filters different transaction categories |
| Transaction Medium | Filters banking channels |

These features allow users to explore the data dynamically and compare different customer and transaction segments.

### Dashboard Preview

Add your dashboard screenshot here:

```markdown
![Bank Customer Analytical Dashboard](images/bank-dashboard.png)
```

---

##  Key Performance Indicators (KPIs)

| KPI | Result |
|---|---:|
| Total Customers | 2,941 |
| Total Transactions | 3,001 |
| Total Loan Taken | ₦1.01 Trillion |
| Transaction Mediums (Dashboard Count) | 10 |
| Transaction Types (Dashboard Count) | 7 |

*Note: The dashboard counts include one blank record flagged as #N/A. Excluding this record gives 9 transaction mediums and 6 transaction types.*

---

##  Key Business Insights

### 1. Transaction Behaviour

Money Transfer (712) and Money Deposit (630) are the most common transaction types, accounting for approximately 45% of recorded transactions.

### 2. Banking Channel Preferences

Bank branches (777), Mobile (688), and ATM (510) account for approximately 66% of total transactions.

Mobile banking demonstrates strong adoption, with transaction volumes approaching those of physical branches.

### 3. Customer Demographics

The customer base is almost evenly distributed by gender:

| Gender | Customers |
|---|---:|
| Female | 1,500 |
| Male | 1,473 |

### 4. Loan Distribution by Gender

Female customers account for a larger share of the loan portfolio.

| Gender | Loan Value |
|---|---:|
| Female | ₦552.3 Billion |
| Male | ₦458.1 Billion |

Female customers account for approximately 54.7% of total lending.

### 5. Geographical Loan Distribution

The top five states by loan exposure are:

| Rank | State | Loan Value |
|---:|---|---:|
| 1 | Lagos | ₦255.74 Billion |
| 2 | Abuja | ₦84.62 Billion |
| 3 | Osun | ₦79.94 Billion |
| 4 | Anambra | ₦73.33 Billion |
| 5 | Kano | ₦69.15 Billion |

Lagos accounts for approximately 25% of the entire loan portfolio, indicating geographical concentration.

### 6. Customer Account Preferences

| Account Type | Customers |
|---|---:|
| Domiciliary | 1,000 |
| Current | 600 |
| Savings | 418 |
| Corporate | 406 |
| Joint | 400 |
| Fixed Deposit | 116 |

Domiciliary accounts represent the largest product category, while Fixed Deposit accounts have the lowest adoption.

---

##  Business Recommendations

Based on the findings, I developed the following recommendations:

1. **Improve Mobile Banking:** Invest in mobile banking functionality, reliability, and customer onboarding to strengthen digital adoption.

2. **Encourage Digital Transactions:** Introduce targeted campaigns to encourage customers to use internet banking, POS, and card services.

3. **Diversify Loan Exposure:** Reduce geographical concentration in Lagos by exploring lending opportunities in other states.

4. **Strengthen Loan Portfolio Management:** Monitor loan exposure across customer segments while developing appropriate credit management strategies.

5. **Promote Fixed Deposit Products:** Introduce targeted savings and fixed-deposit campaigns to increase adoption.

6. **Expand Customer Rewards:** Develop a tiered loyalty programme using the existing 2% reward structure to improve customer retention.

7. **Improve Data Governance:** Make critical customer and transaction fields mandatory to reduce missing records and reporting inconsistencies.

---



---

##  Conclusion

This project demonstrates the practical application of Microsoft Excel in transforming fragmented banking data into meaningful business intelligence.

From data cleaning and consolidation to PivotTable analysis and interactive dashboard development, the project covers the complete data analytics process.

The findings provide valuable insights into customer behaviour, transaction preferences, loan distribution, geographical exposure, and banking product adoption.

Beyond visualisation, the project demonstrates how data analytics can support strategic planning, operational improvement, customer engagement, and informed business decisions.

---

##  About the Analyst

**Ugwoke Martins Amamchukwu**  
Data Analyst | Excel | Power BI | Business Intelligence | Data Visualisation

I am passionate about transforming raw data into meaningful insights that help businesses understand performance, identify opportunities, and make better decisions.

### Core Skills

- Data Cleaning and Preparation
- Microsoft Excel
- Data Analysis
- PivotTables
- Dashboard Development
- Business Intelligence
- Data Visualisation
- Business Analysis
- Data Storytelling

**Let's connect and explore how data can drive better business decisions.**

---
