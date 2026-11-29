# Civil-Rights-Data-Analytics
This project provides an end-to-end data analysis solution for Civil Rights Data Analytics: Harassment and Bullying in U.S. Public Schools
# Civil Rights Data Analytics: Harassment and Bullying in U.S. Public Schools

 
**Tech Stack:** Excel • MySQL • Python (`pandas`, `NumPy`, `SQLAlchemy`, `matplotlib`, `seaborn`) • Tableau

---

## 📌 Project Overview
This end-to-end data analytics project investigates reported harassment and bullying across U.S. public schools using Civil Rights Data Collection (CRDC) records covering **51 reporting units** (50 U.S. states and the District of Columbia). 

Raw CRDC files arrive fragmented across numerous wide tables with text-formatted numbers and mixed national summary rows. This pipeline transforms those raw extracts into a validated relational database in **MySQL**, reshapes and scores state-level risk in **Python**, and delivers **29 interactive worksheets across 4 dashboards** in **Tableau**.

### Core Business Question
> *Where are harassment allegations being recorded, which student demographics are most affected, and do school systems respond with disciplinary action in proportion to reported incidents?*

---

## 🔍 Key Findings & Analytical Insights
* **National Scale:** **135,192** harassment allegations were recorded across **96,360** public schools—averaging **140.3 allegations per 100 schools** nationally.
* **Primary Harassment Categories:** 
  * **Sex-based:** 41.1% (55,579)
  * **Race, Color, or National Origin:** 22.9% (30,913)
  * **Sexual Orientation:** 16.4% (22,143)
  * **Disability:** 11.4% (15,345)
  * **Religion:** 8.3% (11,212)
* **Geographic Concentration:** **Illinois, California, and New York** alone account for **36.0%** of all recorded allegations, while the top 10 states represent **61.2%**.
* **Reporting Disparities:** Allegation rates per 100 schools range from **3.8 in Florida** to **654.5 in Rhode Island**, alongside high zero-incident rates in states like Alaska (68.33%) and Florida (61.67%). This wide gap demonstrates that recorded totals reflect **reporting transparency and compliance** just as much as underlying incident rates.
* **Student Demographics & Discipline:** Across tracked student records (**76.5K** reported incidents vs. **91.1K** disciplined students), female students account for **51.8%** of victims compared to **48.2%** male, while students protected under IDEA make up **18.2%** of reported victims.

---

## 🏗️ System Architecture & Data Pipeline

The project follows a layered analytics architecture where each tool handles a specialized stage of the workflow:

```text
Raw CRDC Files 
   └──► Excel (Initial data cleaning, formatting checks, CSV conversion)
         └──► MySQL (Star schema design, primary/foreign keys, SQL queries)
               └──► Python (Unpivot 12 wide tables, compute severity scores, export)
                     └──► Tableau (LOD calculations, 29 worksheets, 4 dashboards)
```

| Layer | Tool | Responsibility |
| :--- | :--- | :--- |
| **Initial Preparation** | **Excel** | Initial data cleaning, formatting validation, and converting raw files into standardized CSV format. |
| **Storage & Integrity** | **MySQL** | Relational star-schema modeling (`CivilRights` database), primary/foreign key constraints, `UNION ALL` school metric views, and exploratory SQL queries. |
| **Transformation & Scoring** | **Python** | Automated ETL via `SQLAlchemy` and `pandas` to unpivot 12 wide student tables into a unified fact table, assign quintile-based `severity_score` (1–5) and `sdf_severity_status` (`high`, `medium`, `low`), and verify distributions with `seaborn`. |
| **Reporting & Visualization** | **Tableau** | Custom `FIXED` LOD expressions, accountability ratios, fidelity quadrants, and 4 interactive dashboards. |

---

## 🗄️ Database & ETL Highlights
* **Star Schema Design:** Built around `fact_harassment_incidents` linked via foreign keys to master dimension tables (`states`, `dim_demographics`, `dim_metrics`) alongside `allegations_summary` and `vw_state_school_metrics`.
* **Automated Reshaping:** Python loops through 12 wide demographic tables (`disability_reported_female`, `race_disciplined_male`, etc.), strips formatting characters, handles null/negative anomalies, maps lookup IDs, and loads clean records directly back to MySQL and CSV.
* **Cross-Layer Reconciliation:** Verified 100% numerical agreement across SQL, Python, and Tableau—confirming state-level sums match federal national control rows across all 51 jurisdictions and all 5 allegation categories.

---

## 📊 Tableau Dashboards
The Tableau workbook organizes 29 worksheets into four interactive views:
1. **Executive Summary:** High-level KPIs (96.36K schools, 76.5K reported incidents, 91.1K disciplined), Top 10 states by student count, severity risk map, regional gender splits, and a demographic incident heatmap.
2. **CRDC (Student Demographics & Severity):** State severity rankings, IDEA vs. Non-IDEA regional breakdowns, gender victim shares, and a *Victim Reporting vs. Disciplinary Action* scatter plot benchmarked against national medians.
3. **Groups & Reporting:** Breakdown of vulnerable student groups (IDEA, Section 504, English Learners), state-by-state allegation category shares, zero-recorded case percentages, and low-coverage school reporting flags.
4. **Scorecard:** Accountability metrics comparing per-100-school incident rates against disciplinary escalation ratios to flag potential under-reporting risks.

---

## ⚠️ Limitations & Future Enhancements
* **Reporting vs. Actual Prevalence:** Low allegation counts may signal under-reporting rather than safer school environments; quintile severity scores represent relative state rankings rather than absolute risk thresholds.
* **Overlapping Categories:** CRDC demographic counts overlap across race, sex, and disability categories and cannot be summed for unique headcounts.
* **Next Steps:** Incorporate multi-year CRDC releases for longitudinal trend analysis, normalize metrics per 1,000 enrolled students, and drill down to district-level records.

---

## 👤 Author
**R. Yesodha**  
*Data Analytics Portfolio Project — MySQL | Python | Tableau*
