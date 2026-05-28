# Hospital Emergency Room (ER) Performance Dashboard

## 📌 Project Overview
This repository contains a **Data Analytics and Visualization Dashboard** focused on monitoring, analyzing, and improving Hospital Emergency Room (ER) operations. The goal of this project is to track daily operations, understand patient wait times, and provide data-driven insights to healthcare administrators to optimize hospital resource allocation and enhance patient care.

The analytics and data aggregation were performed on the raw dataset [hospital_data_analysis.xlsx](hospital_data_analysis.xlsx), and the final insights were visualized as an interactive, executive-level dashboard shown in [hospital emergency room project.png](hospital_emergency%20room%20project.png).

---

## 📸 Dashboard Preview
![Hospital ER Dashboard](hospital%20emergency%20room%20project.png)

---

## 📊 Key Insights & Metrics Covered
The dashboard tracks several critical Key Performance Indicators (KPIs) for the ER department during the reporting period:

* **Patient Volume:** Successfully processed a total of **513 patients** within the reporting month.
* **Operational Efficiency:** The **Average Wait Time** was recorded at **36.32 minutes**. However, the **Patient Attend Status** reveals an operational bottleneck, with **62% of cases delayed** and only **38% handled on time**.
* **Service Quality:** The average **Patient Satisfaction Score** stands at **4.96 out of 10**, signaling a strong need for process improvement.
* **Admission Conversion:** Out of all ER visits, **52% of patients (269)** were admitted to the hospital for further treatment, while **48% (244)** were discharged after receiving ER care.
* **Demographics & Referrals:**
  * **Gender Distribution:** ER visits consisted of **53% Male** and **47% Female** patients.
  * **Age Profile:** The highest patient volume belongs to pediatric and teenage groups, specifically **0–09 years** (76 patients) and **10–19 years** (69 patients).
  * **Department Referrals:** A major portion of patients (299) arrived with no specific referral. Among specialized departments, **General Practice** (103) and **Orthopedics** (65) received the highest number of referrals.

---

## 🛠️ Tech Stack & Tools Used
* **Data Processing & Aggregation:** Microsoft Excel (Pivot Tables & Data Modeling) / Python (Pandas) – used to clean raw ER data, handle missing fields, and aggregate values by dates and departments.
* **Data Visualization:** Advanced Excel / Power BI – used to design dynamic KPI cards, donut charts, bar charts, and historical trend lines.
* **Interactivity:** Implemented dynamic **Slicers (Month-wise and Year-wise for 2023/2024)** allowing stakeholders to drill down into specific timelines effortlessly.

---

## 💡 Business Value & Impact
1. **Bottleneck Identification:** By highlighting that **62% of patients experience delays**, the dashboard helps hospital management pin down peak hours and adjust staff scheduling to reduce wait times.
2. **Resource Management:** Tracking demographic data and department referrals (like the high load on Orthopedics) enables the hospital to allocate beds, doctors, and medical equipment more effectively.
3. **Enhancing Patient Experience:** Correlating the low satisfaction score (4.96) with high wait times gives hospital heads a clear data-driven roadmap to improve quality of care.

---

## 📁 Repository Structure
```text
├── hospital_data_analysis.xlsx       # Raw and processed dataset (Pivot tables)
├── hospital emergency room project.png # Screenshot of the final interactive dashboard
└── README.md                         # Project documentation (This file)
