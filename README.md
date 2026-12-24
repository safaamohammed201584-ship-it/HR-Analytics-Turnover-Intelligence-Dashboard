# 📊 HR Analytics & Turnover Intelligence Dashboard

An end-to-end interactive **Microsoft Power BI** business intelligence solution analyzing **3,520 employees** across **4 locations**, **13+ departments**, and **6 hiring years (2013–2018)**. Featuring a dark-mode executive UI, top navigation buttons, and synchronized slicers, this 5-page report uncovers critical turnover drivers, compensation structures, and performance retention risks.

<img width="864" height="1152" alt="a9299e93-6e60-4146-a241-c78f641e2500" src="https://github.com/user-attachments/assets/bbc5881b-377e-48c4-9b49-fd8a62968b55" />

---

## 📈 Key Metrics at a Glance

| Metric | Verified Value | Scope / Context |
| :--- | :--- | :--- |
| **Total Employees** | **3,520** | 1,766 Active (50.17%) · 1,754 Inactive (49.83%) |
| **Overall Turnover Rate** | **49.83%** | Nearly half of the workforce exited; highest in Payroll (54.36%) |
| **Total Annual Payroll** | **\$335.27M** | Full-Time: \$167.5M (49.96%) · Part-Time: \$167.8M (50.04%) |
| **Average Annual Salary** | **\$95.25K** | Ranges narrowly from \$94.28K to \$96.24K across job classifications |
| **Gender Distribution** | **50.2% / 49.8%** | 1,767 Male (1.77K) · 1,753 Female (1.75K) |
| **Average Sick Days** | **6.5 Days** | Consistent across locations and employment types |

---

## 🖼️ Dashboard Preview 
## 📑 Dashboard Pages (5 Interactive Views)

### 1. HR Analytics Overview
**HR Analytics Overview:** Executive summary cards covering total headcount (3,520), payroll (\$335.27M), average salary (\$95.25K), turnover vs. retention split (50% / 50%), average sick days (6.5), dataset dimensions, and key business questions.
![HR Analytics Overview](screenshots/1_overview.png)
<img width="1707" height="927" alt="Screenshot 2026-12-24 162322" src="https://github.com/user-attachments/assets/bf3e5e6b-2f39-4dd9-90de-e1102f10a37a" />


### 2. Workforce & Hires
**Workforce & Hires:** Headcount breakdown by department and gender (Tech Support, Finance, HR, Advertising, R&D, Media Relations, Payroll), business unit distribution across 4 cities (**Houston**, **New York City**, **Seattle**, **Los Angeles**), and annual hiring trends from **2013 to 2018** (peaking at **622 hires in 2018** after a dip to 546 in 2017).
![Workforce & Hires](screenshots/2_workforce_hires.png)
<img width="1647" height="932" alt="Screenshot 2026-12-24 161553" src="https://github.com/user-attachments/assets/d263afd7-e967-4c6e-9d2f-7daa90434629" />


### 3. Demographics & Salary Analytics
**Demographics & Salary Analytics:** Compensation and headcount analysis across job classifications (\$96.24K to \$94.28K), salary groups (Groups A–D, with Group C leading payroll at \$86.72M), education levels (Doctor 25.48%, Masters 25.23%, College 24.8%, Bachelor 24.49%), and job type split (Full-Time vs. Part-Time).
![Demographics & Salary](screenshots/3_demographics_salary.png)
<img width="1651" height="922" alt="Screenshot 2026-12-24 161618" src="https://github.com/user-attachments/assets/74a21685-11a2-46c1-8bf5-6e9636fd825c" />


### 4. Turnover & Performance
**Turnover & Performance:** Attrition deep-dive by department (**Payroll 54.36%**, **Customer Relations 52.42%**, **Advertising 52.02%** vs. **Quality Assurance 44.21%**), tenure in current role (1–3 years), and performance rating tiers (**Outstanding** employees exhibit the highest turnover at **54.22%** vs. **47.23%** for **Good**).
![Turnover & Performance](screenshots/4_turnover_performance.png)
<img width="1661" height="927" alt="Screenshot 2026-12-24 161640" src="https://github.com/user-attachments/assets/ff6f8529-6a91-467b-9d91-eb8c93eb749b" />


### 5. Key Insights & Action Plan
**Key Insights & Action Plan:** Executive synthesis highlighting 4 core findings and actionable recommendations for leadership to curb top-performer attrition and align pay bands with performance.
![Business Insights](screenshots/5_business_insights.png)
<img width="1577" height="861" alt="Screenshot 2026-12-24 161654" src="https://github.com/user-attachments/assets/b266abbb-8971-4cce-a2fd-6161ee460fa3" />

---
## 💡 Key Executive Insights & Recommendations

* **Losing Top Performers:** Nearly half of the workforce has left (**49.83%**), and **Outstanding** performers have the highest exit rate (**54.22%** vs. **47.23%** for Good performers).  
  * *Action:* Audit promotion paths, performance bonuses, and retention incentives for high achievers.
* **High-Turnover Departments:** **Payroll (54.36%)**, **Customer Relations (52.42%)**, and **Advertising (52.02%)** suffer the highest attrition, whereas **Quality Assurance (44.21%)** is the most stable.  
  * *Action:* Conduct exit interviews and pulse surveys in Payroll and Customer Relations to resolve workload bottlenecks.
* **Flat Compensation Structure:** Average pay varies minimally across job types and education levels (**\$94.28K to \$96.24K**), offering little financial differentiation for higher qualifications or top ratings.  
  * *Action:* Restructure pay bands and annual raises to reward performance tiers and specialized skills.
* **Balanced Hiring & Regional Spread:** Gender split is nearly equal (**50.2% Male / 49.8% Female**), and headcount is evenly distributed across Houston, New York City, Seattle, and Los Angeles.  
  * *Action:* Maintain balanced hiring while prioritizing backfills in high-turnover departments.

---

## 🛠️ Tech Stack
* **Microsoft Power BI Desktop:** Custom dark-themed UI, page navigation buttons, KPI cards, and interactive slicers (Employment Type, Gender, Marital Status, Location).
* **Power Query (M):** Data cleaning, transformation, and standardization.
* **DAX:** Custom measures for Turnover Rate %, Retention Rate %, Payroll aggregations, and Average Salary.

---

## 📂 Repository Structure

```text
HR-Analytics-Turnover-Dashboard/
├── README.md
├── data/               # Raw and cleaned HR dataset files
├── dashboard/          # Power BI (.pbix) report file
└── screenshots/        # High-resolution images of all 5 dashboard pages
```
