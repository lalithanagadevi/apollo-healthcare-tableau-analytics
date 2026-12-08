# apollo-healthcare-tableau-analytics
Interactive Tableau Public dashboard analyzing 9,216 hospital ER patient records, wait-time SLA risks, and department bottlenecks using FIXED LOD expressions.
# Apollo Hospitals Healthcare Operations & Wait-Time Analytics (Tableau)

🔗 **[View Live Interactive Tableau Dashboard](https://tableau.com)**

## 📌 Project Overview
Analyzed **9,216 Emergency Room patient records** using **Tableau Public** to evaluate patient inflow, department bottlenecks, and service-level wait-time risks.

## ⚙️ Key Features & Calculations
* **FIXED LOD Expression:** `{ FIXED [Department Referral] : AVG([Patient Waittime]) }` to benchmark average wait times across departments.
* **SLA Risk Flagging:** Categorized patients into `Delayed (>30 Mins)` vs `On-Time (<=30 Mins)` to track service delays.
* **Interactive Cross-Filtering:** Built a 4-panel executive dashboard covering KPI Summary (`9,216` patients, `35 mins` avg wait, `5/10` satisfaction), Department Load, Monthly Trends, and Age/Gender Demographics.

## 📊 Dashboard Preview
<img src="dashboard_preview.png" alt="Apollo Hospitals Tableau Dashboard" width="750"/>
