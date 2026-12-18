# Medical Lab Performance Dashboard

**By Shahd Elsayed Ahmed** — Data Analysis Final Project

🔗 **Live dashboard (Looker Studio):** https://datastudio.google.com/reporting/79905729-b0a5-4592-bbc8-acd5a618892b/page/vpmFG?projectNumber=1023684646485

📄 **Full report:** [Medical-Lab-Final-Project-Report.pdf](Medical-Lab-Final-Project-Report.pdf)

## About the project

I analyzed medical laboratory data covering **3,000 orders** from **1,480 patients** across **4 branches** (June–November 2026) and built a three-page interactive dashboard in **Looker Studio** with a medical blue/teal theme, sidebar filters (date, branch, visit type, test category, payment type, SLA status), and navigation buttons between pages.

## Dashboard pages

### 1. Executive Overview
KPI scorecards (orders, patients, net revenue, average order value, on-time %, average satisfaction), monthly revenue and orders, revenue by branch, orders by test category, and satisfaction by SLA status.

![Executive Overview](images/executive-overview.png)

### 2. Operations & SLA
Delayed orders, actual vs expected turnaround time, critical results, delayed % by branch and test category, and satisfaction for on-time vs delayed results.

![Operations and SLA](images/operations-sla.png)

### 3. Patients & Revenue
Orders by age group and gender, revenue by payment type, top tests by orders and revenue, and walk-in vs home-collection satisfaction.

![Patients and Revenue](images/patients-revenue.png)

## Key numbers

| Metric | Value |
|---|---|
| Total orders | 3,000 |
| Patients | 1,480 |
| Net revenue | EGP 757,126.5 |
| Average order value | EGP 252.38 |
| On-time SLA | 65.33% |
| Delayed orders | 1,040 (34.7%) |
| Average satisfaction | 4.11 / 5 |
| Critical results | 126 |
| Avg actual turnaround time | 13.91 hours |
| Avg expected turnaround time | 7.29 hours |

## Key findings

1. **Delay is the number-one problem.** Satisfaction is **4.76/5** when results arrive on time and drops to **2.87/5** when they are delayed.
2. **Actual turnaround time is nearly double the target** (13.91 vs 7.29 hours), and about a third of orders are delayed.
3. **Ismailia – El Sheikh Zayed is the strongest branch** with 1,197 orders and EGP 308,134.5 in revenue.
4. **Biochemistry drives revenue** with EGP 362,627 (47.9% of net revenue).
5. **CBC is the most ordered test** (699 orders), while **Vitamin D is the top revenue test** (about EGP 122,023).
6. **Home-collection satisfaction lags walk-in visits** (3.51 vs 4.22).
7. **Cash payments are 45.1% of orders**, and syndicate/insurance discounts are a large share worth reviewing.

## Recommendations

- Monitor the on-time SLA daily, with early alerts for orders close to breaching their deadline.
- Prioritize the most delayed tests and branches, since improving them directly improves satisfaction.
- Improve the home-visit experience: tighter appointment windows and status updates for patients.
- Review syndicate/insurance discount policy and its effect on net revenue per order.
- Build growth plans around the strongest branch and the Biochemistry category.

## Tools

Looker Studio · Google Sheets · Excel (data cleaning)
