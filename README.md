# HR Attrition & Workforce Engagement Dashboard (Power BI)

An interactive three-page Power BI dashboard analyzing employee attrition volume, proportional turnover rates, engagement sentiment, and compensation drivers across 1,470 employee records (IBM HR Analytics dataset).

---

## Dashboard Previews

### 1. Attrition Snapshot - Count Perspective
![Attrition Count Perspective](<Attrition Count.png?raw=true>)

### 2. Attrition Snapshot - Rate & Driver Perspective
![Attrition Rate Perspective](<Attrition Rate.png>)

### 3. Workforce & Engagement Snapshot
![Workforce and Engagement Snapshot](<Workforce Engagement.png>)

---

## Key Analytical Findings

* **Organization Attrition & Financial Impact:** **16.12% attrition rate** (`237` exits out of `1,470` total employees; `1,233` active), representing an estimated **$6.81M** in replacement costs (modeled at 50% of annual salary as per SHRM guidelines).
* **Attrition Count vs. Attrition Rate Perspective:** While **Research & Development** accounts for the highest raw volume of exits (`129`), **Sales** (`20.63%`) and **Human Resources** (`19.05%`) experience the highest proportional attrition rates.
* **High-Risk Job Roles:** **Sales Representatives** experience a **39.76%** attrition rate (`33` exits), followed by **Laboratory Technicians** (`23.94%`, `62` exits) and **Human Resources** (`23.08%`, `12` exits).
* **Overtime as a Primary Driver:** Employees working overtime leave at nearly **3x the rate** (`30.51%`) of those who do not (`10.44%`).
* **Compensation:** Exited employees earn **30% less on average** (`$4,787/mo` vs. `$6,833/mo` for active staff) rate** (`30.51%`) of those who do not (`10.44%`).
* **Commute Distance and Promotion Gaps:** Exited employees commute farther (`10.63` vs. `8.92` distance units), whereas time since last promotion (`1.95` vs. `2.23` years) is not a primary differentiator.

* **Early-Tenure & Age Band Concentration:** **68.4%** of exits (`162` of `237`) occur within the **0–5 years** tenure bracket, with turnover peaking in the **31–35** (`60`) and **36–40** (`59`) age bands.

---

## HR Recommendations

1. **Overtime Governance & Workload Balancing:** Audit overtime distribution (`30.51%` attrition among overtime staff) in Sales and R&D to curb burnout-driven turnover.
2. **Targeted Retention for High-Rate Roles:** Prioritize compensation benchmarking, incentive structure reviews, and career pathing for **Sales Representatives** (`39.76%` attrition) and **Laboratory Technicians** (`23.94%` attrition).
3. **Early-Lifecycle Onboarding & Retention (0–5 Years):** Implement structured 30-, 60-, and 90-day stay interviews alongside regular performance reviews, R&R programs, and clear career progression pathways to address the **68.4%** attrition concentration within the first 5 years.
4. **Equitable Hybrid & Flexible Work Policies:** Evaluate standardized hybrid work arrangements across eligible departments and roles to reduce commute-related attrition (`10.63` avg distance among exited staff vs. `8.92` for active staff) while maintaining internal equity and team fairness.

---

## Technical Summary

* **Tools:** Power BI Desktop, DAX
- **DAX & Data Modeling:** Created explicit DAX measures for **Attrition Rate (%)** and **Estimated Turnover Cost**, used standard aggregations (`SUM`, `AVERAGE`, `COUNT`), and built custom `SWITCH` sorting columns to order **Age Bands** and **Tenure Brackets** chronologically.
- **Interactive Design:** Structured three pages with cross-filtering slicers (**Department**, **Job Role**, **Experience Level**) and visual-level filters to isolate active vs. exited employee metrics.
