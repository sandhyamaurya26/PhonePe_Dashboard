# PhonePe Payment Insights Dashboard

## Overview

The PhonePe Payment Insights Dashboard is an interactive Power BI project developed to analyze digital payment transactions and user behavior. The dashboard provides key business insights by monitoring transaction performance, payment success rate, service-wise contribution, user demographics, and transaction trends over time.

This project demonstrates data modeling, DAX calculations, and interactive dashboard development using Power BI.

---

## Dashboard Preview

![Dashboard Preview](phonepe_dashboard.png)

---

## Project Objectives

- Analyze overall transaction performance.
- Monitor transaction value and user growth.
- Track payment success rate.
- Identify the highest contributing services.
- Compare weekday and weekend transaction activity.
- Analyze age segment contribution.
- Generate business insights for decision-making.

---

## Tools & Technologies

- Power BI Desktop
- Power Query
- DAX
- Microsoft Excel
- Data Modeling

---

## Dataset

The dashboard is built using multiple Excel files connected through the **User_ID** field.

### Users Table

| Column |
|----------|
| User_ID |
| Name |
| Age |
| Join_Date |

### Transactions Table

| Column |
|----------|
| Transaction_ID |
| Amount |
| User_ID |
| Service |
| Service Type |
| Payment_Status |
| Reason |
| Date |

### Data Model

```
Users (User_ID)
        │
        │ One-to-Many
        ▼
Transactions (User_ID)
```

---

## Dashboard Features

- Total Transactions
- Total Transaction Value
- Total Users
- Payment Success Rate
- Monthly Transaction Trend
- Age Segment Contribution
- Transaction Value by Service
- Top 5 Users by Transaction Value
- Weekday vs Weekend Usage Analysis
- Interactive Month Filter
- Dynamic Business Insights

---

## Key Insights

- Loan services generate the highest transaction value.
- Weekday transactions are significantly higher than weekend transactions.
- The overall payment success rate is approximately 96%.
- Millennials and Gen X contribute the highest transaction volume.
- Monthly transaction trends remain stable with moderate fluctuations throughout the year.

---

## Repository Structure

```
PhonePe-Payment-Insights/
│
├── Dashboard.pbix
├── Dataset.xlsx
├── Dashboard.png
└── README.md
```

---

## Skills Demonstrated

- Data Cleaning
- Data Transformation
- Data Modeling
- DAX Measures
- KPI Development
- Business Intelligence
- Data Visualization
- Dashboard Design
- Business Storytelling

---

## Future Enhancements

- State-wise transaction analysis
- Payment method analysis
- Year and Quarter filters
- Drill-through reports
- Mobile dashboard layout

---

## Author

**Sandhya Mahendra Mourya**

B.Sc. Information Technology (2026)

Data Analyst | Power BI | SQL | Python | Advanced Excel

GitHub: https://github.com/sandhyamaurya26

LinkedIn: https://www.linkedin.com/in/sandhya-mourya-a92475286/
